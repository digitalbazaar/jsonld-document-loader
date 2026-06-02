# JSON-LD Document Loader _(jsonld-document-loader)_

[![Build Status](https://img.shields.io/github/actions/workflow/status/digitalbazaar/jsonld-document-loader/main.yml)](https://github.com/digitalbazaar/jsonld-document-loader/actions/workflows/main.yml)
[![NPM Version](https://img.shields.io/npm/v/jsonld-document-loader.svg)](https://npm.im/jsonld-document-loader)

> A document loader API for jsonld.js.

## Table of Contents

- [Background](#background)
- [Security](#security)
- [Install](#install)
- [Usage](#usage)
- [Contribute](#contribute)
- [Commercial Support](#commercial-support)
- [License](#license)

## Background

JSON-LD processing libraries like
[jsonld.js](https://github.com/digitalbazaar/jsonld.js) need a _document
loader_ — a function that fetches a JSON-LD context or document by URL.
`jsonld-document-loader` provides a builder API for assembling such a loader
from static context maps, DID resolvers, and custom protocol handlers, so that
production applications can avoid runtime network fetches for well-known
contexts.

## Security

TBD

## Install

- Node.js >= 18 is required.

### NPM

```sh
npm install --save jsonld-document-loader
```

### Development

```sh
git clone https://github.com/digitalbazaar/jsonld-document-loader.git
cd jsonld-document-loader
npm install
```

## Usage

### Quick start

```js
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

const jdl = new JsonLdDocumentLoader();

// Register a static context (no network required)
jdl.addStatic('https://example.com/my-context/v1', {
  '@context': {
    '@version': 1.1,
    name: 'https://schema.org/name',
    homepage: {'@id': 'https://schema.org/url', '@type': '@id'}
  }
});

// Build the loader function and pass it to any jsonld.js-based library
const documentLoader = jdl.build();

const {document} = await documentLoader('https://example.com/my-context/v1');
```

---

### `addStatic(url, document)`

Registers a single URL → document mapping. The document is deep-cloned on
registration, so later mutations to the original object do not affect the
loader.

```js
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

const jdl = new JsonLdDocumentLoader();

jdl.addStatic('https://example.com/my-context/v1', {
  '@context': {
    '@version': 1.1,
    name: 'https://schema.org/name'
  }
});

const documentLoader = jdl.build();
// Pass documentLoader to jsonld, jsonld-signatures, @digitalbazaar/vc, etc.
```

---

### `addDocuments({documents})`

Registers many URL → document pairs from any iterable that yields
`[url, document]` entries — including a `Map`. Useful for adding an entire
context package at once.

```js
import {contexts as credContexts} from '@digitalbazaar/credentials-context';
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

const jdl = new JsonLdDocumentLoader();

// credContexts is a Map; addDocuments accepts any iterable of [url, doc] pairs
jdl.addDocuments({documents: credContexts});

const documentLoader = jdl.build();
```

---

### `setDidResolver(resolver)`

Installs a DID resolver as the handler for `did:` URIs. Any object that
exposes a `.get({url})` method works — including
[`@digitalbazaar/did-io`](https://github.com/digitalbazaar/did-io)'s
`CachedResolver`.

The example below resolves `did:key` DIDs using
[`@digitalbazaar/did-method-key`](https://github.com/digitalbazaar/did-method-key)
and Ed25519 keys:

```js
import * as didKey from '@digitalbazaar/did-method-key';
import {Ed25519VerificationKey2020}
  from '@digitalbazaar/ed25519-verification-key-2020';
import {CachedResolver} from '@digitalbazaar/did-io';
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

// Register the Ed25519 key type with the driver (required since v5)
const driver = didKey.driver();
driver.use({
  multibaseMultikeyHeader: 'z6Mk',
  fromMultibase: Ed25519VerificationKey2020.from
});

const cachedResolver = new CachedResolver();
cachedResolver.use(driver);

const jdl = new JsonLdDocumentLoader();
jdl.setDidResolver(cachedResolver);

const documentLoader = jdl.build();

// Resolve a DID document
const did = 'did:key:z6MkuBLrjSGt1PPADAvuv6rmvj4FfSAfffJotC6K8ZEorYmv';
const {document} = await documentLoader(did);
// document.id === did

// Resolve a verification key by key id
const keyId = `${did}#z6MkuBLrjSGt1PPADAvuv6rmvj4FfSAfffJotC6K8ZEorYmv`;
const {document: keyDoc} = await documentLoader(keyId);
// keyDoc.type === 'Ed25519VerificationKey2020'
```

---

### `setProtocolHandler({protocol, handler})`

Installs a handler for any URI scheme. The handler must expose a
`get({url})` method that returns (or resolves to) a document object.

**Using `jsonld`'s built-in HTTPS loader** (wraps the bare function in an
object with a `.get()` method, as required by this API):

```js
import jsonld from 'jsonld';
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

const jdl = new JsonLdDocumentLoader();

// jsonld.documentLoader is a plain function; wrap it as a handler object
jdl.setProtocolHandler({
  protocol: 'https',
  handler: {get: ({url}) => jsonld.documentLoader(url)}
});

const documentLoader = jdl.build();
const {document} = await documentLoader('https://www.w3.org/ns/credentials/v2');
```

**Using a custom protocol handler:**

```js
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

const ipfsHandler = {
  get({url}) {
    // resolve url, return a document object
    return {'@context': {'ex': 'https://example.org/'}};
  }
};

const jdl = new JsonLdDocumentLoader();
jdl.setProtocolHandler({protocol: 'ipfs', handler: ipfsHandler});
```

---

### `clone()`

Creates an independent copy of the loader — same registered documents and
protocol handlers, but mutations to the clone do not affect the original.
Useful when one base loader needs to be extended differently for different
contexts (e.g., per-request or per-tenant).

```js
import {contexts as credContexts} from '@digitalbazaar/credentials-context';
import {JsonLdDocumentLoader} from 'jsonld-document-loader';

// Base loader shared across the application
const base = new JsonLdDocumentLoader();
base.addDocuments({documents: credContexts});

// Per-request clone with an additional context
const extended = base.clone();
extended.addStatic('https://example.com/my-context/v1', {
  '@context': {'name': 'https://schema.org/name'}
});

const baseLoader = base.build();
const extendedLoader = extended.build();

// baseLoader cannot fetch 'https://example.com/my-context/v1' — it throws
// extendedLoader can fetch it, and both can fetch VC contexts
```

---

## Contribute

See [the contribute file](https://github.com/digitalbazaar/bedrock/blob/master/CONTRIBUTING.md)!

PRs accepted.

If editing the Readme, please conform to the
[standard-readme](https://github.com/RichardLitt/standard-readme) specification.

## Commercial Support

Commercial support for this library is available upon request from
Digital Bazaar: support@digitalbazaar.com

## License

[New BSD License (3-clause)](LICENSE) © Digital Bazaar
