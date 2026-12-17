# Triton Masked Mean Pooling

Standalone release workspace for a Triton kernel that averages valid token vectors while skipping padding. The planned Python entry point is `masked_mean_pool(token_embeddings, attention_mask)`.

- `kernel/` holds the Triton source and minimal Python wrapper.
- `examples/` holds a synthetic usage example.

Add the Hugging Face build configuration and license before release. Document supported devices, dtypes, shapes, and empty-mask behavior once verified. The release bundle consists of the kernel, wrapper, packaging artifacts, license, and synthetic example.

Status: repository scaffold.
