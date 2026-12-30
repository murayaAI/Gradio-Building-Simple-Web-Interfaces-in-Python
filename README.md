# Gradio-Building-Simple-Web-Interfaces-in-Python
A hands-on notebook exploring Gradio in Python: building simple web interfaces with textboxes, buttons, image uploads and custom layouts.
# Exploring Gradio: Building Simple Web Interfaces in Python

This notebook explores [Gradio](https://www.gradio.app/), a Python library for
turning functions and machine learning models into interactive web apps, without
writing HTML, CSS or JavaScript.

## What it covers

- **Textboxes:** accepting and displaying text
- **Buttons:** running a Python function on click
- **Image upload:** accepting an image from the user
- **Layouts:** arranging components with `gr.Blocks`, `gr.Row` and `gr.Column`

## Getting started

```bash
pip install gradio notebook
jupyter notebook
```

Open the notebook and run the cells in order. Each app appears below its cell.

## What I learned

- An image component needs `interactive=True`, or must be used as an event
  input, before the upload area appears.
- `share=True` creates a temporary public link to the app.

## Next steps

Connect these components to a Hugging Face model, such as a text or image classifier.

## Author

**Wilfred Muraya** | [GitHub](https://github.com/murayaai)
