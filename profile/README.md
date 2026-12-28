<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/astranthic/.github/main/profile/logo-white.png">
  <img src="https://raw.githubusercontent.com/astranthic/.github/main/profile/logo.png" alt="Astranthic" height="64">
</picture>

### We build open tools that read research papers

A paper is made for human eyes. Software that wants to use it has to get the words out of the PDF, work out what is a title, a
section or a reference, and then find the few sentences that matter. That is slow, and it gets expensive when a language model has to
read every page. We are building a tool for each of those steps.

| Project | What it does | State |
|---|---|---|
| [**fast-pdf-extractor**](https://github.com/astranthic/fast-pdf-extractor) | Gets the text out of PDFs, very fast. For Python, Node.js and Rust, with no dependencies | Ready to try |
| [**romaparse**](https://github.com/astranthic/romaparse) | Turns a paper into title, authors, sections and references | In development |
| [**romaskim**](https://github.com/astranthic/romaskim) | Finds the sentences of a paper that answer your questions, so a model reads less | Experimental |

**How we work:** in the open, with measured results and the limits written down next to them. Try the tools on your own papers and
tell us what breaks.
