# Website Analyzer with Ollama

Enter a website URL in Gradio to get a Markdown summary of the page and its site icon when available. The Python notebook brings together HTML parsing, local language model inference and a small browser interface. [View the notebook](brochure_llama.ipynb)

## How it works

1. The notebook fetches a single page with Requests. Beautiful Soup reads its title, removes scripts, styles, images and form inputs, and extracts text from the HTML body.
2. The notebook sends the title and text to Llama 3.2 through Ollama. The prompt asks for a short summary of the main content, including news or announcements when present.
3. The parser resolves the page’s icon link, often a favicon. Gradio displays that image alongside the generated Markdown.

## Run locally

Start Ollama on the same machine as your Jupyter kernel and download the model once.

```sh
ollama pull llama3.2
```

Install the notebook’s Python dependencies in that kernel’s environment.

```sh
python -m pip install requests beautifulsoup4 ollama gradio ipython
```

Open `brochure_llama.ipynb` in Jupyter. To run locally, change `share=True` in the final cell to `share=False` before running the notebook. The original setting requests a public Gradio link. Run the cells in order and enter the full URL of a public page.

## Scope

The notebook reads the HTML returned by the server. Text added later by JavaScript may be missing. It sends the extracted body in a single prompt, so long pages can exceed the model’s context window. The summary is generated text and should be checked against the source.
