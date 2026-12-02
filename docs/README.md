# Code Corrector

Project page for **Code Corrector**. It repairs single-file C and Java programs in three steps: a compiler check, then [FixPass](https://github.com/AngshulMajumdar/FixPass), then an open coding model on Hugging Face ZeroGPU. The compiler judges every change.

- Live demo: https://huggingface.co/spaces/Angshul/Codefixer
- FixPass: https://github.com/AngshulMajumdar/FixPass

## Publish with GitHub Pages

1. Push this folder to a new repository, for example `Codefixer`.
2. In the repository, open **Settings → Pages**. Set **Build and deployment → Source** to *Deploy from a branch*, then choose branch `main` and folder `/ (root)`.
3. The site appears at `https://<user>.github.io/<repository>/`.

## Files

```
index.html          the page
assets/style.css    styles
assets/img/*.svg    illustrations (pipeline, FixPass, model loop, scoring)
```

No build step and no external dependencies.
