# Multimodal Anime Poster Vibe Search (CLIP)

A semantic visual search engine that lets users discover anime using *natural language descriptions of mood, art style, and visual scenes* rather than exact titles or keyword tags.

![App Demo](demo.png)

## How It Works
- *Model:* Uses OpenAI's pre-trained Vision-Language model (openai/clip-vit-base-patch32) via Hugging Face transformers to map both text prompts and poster images into a shared multimodal embedding space.
- *Similarity Matching:* Computes cosine similarity between the user's text query and 25 curated anime key visuals to rank the top 3 visual matches.
- *Interface:* Built with *Gradio* for interactive real-time search.

## Tech Stack
- *Python 3*
- *PyTorch & Hugging Face Transformers* (CLIPModel, CLIPProcessor)
- *Pillow (PIL)* for image preprocessing
- *Gradio* for the web UI

## Quick Start (Google Colab)
1. Open Anime_poster_search.ipynb in Google Colab.
2. Upload Anime_Posters.zip to the Colab runtime and unzip it.
3. Run all cells to launch the interactive Gradio web interface.
