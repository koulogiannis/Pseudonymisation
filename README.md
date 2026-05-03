# Pseudonymisation

## What is?

Pseudonymisation is defined in Art. 4(5) GDPR as “the processing of personal data in such a
manner that the personal data can no longer be attributed to a specific data subject without the
use of additional information, provided that such additional information is kept separately and is
subject to technical and organisational measures to ensure that the personal data are not
attributed to an identified or identifiable natural person.”

## App

Comprehensive .NET 10 library and CLI for pseudonymising sensitive personal data to enable safe analytics 
and sharing. 
Provides configurable, pluggable strategies (deterministic hashing with salt, irreversible hashing, 
reversible tokenisation via AEAD or format-preserving encryption), per-field policy definitions, 
audit logging, key management integration (KMS), retention and rotation controls, and streaming/async processing 
for high throughput. Designed for production: async APIs, proper IDisposable patterns for cryptographic resources, 
dependency-injection friendly components, and built-in tests and samples for common compliance scenarios.

## Getting Started

Prerequisites, how to build and run the project:

- .NET 10 SDK
- Build: `dotnet build`
- Publish: `dotnet publish -c Release -o ./publish`
