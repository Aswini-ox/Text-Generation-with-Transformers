# Text Generation with Transformers 🤖

## Project Overview
Text Generation with Transformers is an Artificial Intelligence project that generates human-like text using pretrained transformer-based language models. It uses the **Hugging Face Transformers library** and **GPT-2** to generate meaningful text based on user-provided prompts.

## Features
- Text generation using GPT-2.
- Support for multiple models: GPT-2, GPT-2 Medium, GPT-2 Large, and DistilGPT-2.
- Interactive Streamlit web interface.
- Command-line text generation.
- Customizable generation parameters.
- Batch text generation for multiple prompts.
- Basic text evaluation metrics.
- Save generated results in JSON format.

## Technologies Used
- Python
- Hugging Face Transformers
- GPT-2
- PyTorch
- Streamlit
- NumPy
- Pandas
- YAML

## Project Structure
```text
Text-Generation-with-Transformers/
├── config/
│   └── config.yaml
├── src/
│   ├── config.py
│   ├── logging_config.py
│   ├── text_generator.py
│   └── visualization.py
├── web_app/
│   └── app.py
├── tests/
│   └── test_text_generator.py
├── cli.py
├── example.py
├── README.md
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Aswini-ox/Text-Generation-with-Transformers.git
cd Text-Generation-with-Transformers
```

Install the required dependencies:

```bash
pip install transformers torch streamlit numpy pandas pyyaml
```

## Run the Project

### Start the Streamlit Web Application

```bash
streamlit run web_app/app.py
```

Open your browser at:

```text
http://localhost:8501
```

### Generate Text Using CLI

```bash
python cli.py generate --prompt "Artificial Intelligence is"
```

### Generate Multiple Text Variations

```bash
python cli.py generate --prompt "The future of AI" --num-sequences 3 --temperature 0.8
```

## Example Input

```text
Artificial Intelligence is
```

## Example Output

```text
Artificial Intelligence is transforming the way people work,
learn, and communicate. It helps automate tasks, analyse information,
and support decision-making across different industries.
```

*The output above is an illustrative example. Actual generated text varies depending on the model and generation settings.*

## Learning Outcomes
- Understanding transformer-based language models.
- Working with Hugging Face pipelines.
- Using GPT-2 for text generation.
- Building an interactive AI application.
- Learning prompt-based text generation and model configuration.

## Internship Details
- **Student Name:** Aswini R I
- **Organization:** The Entrepreneurship Network (TEN)
- **Domain:** Artificial Intelligence / Machine Learning
- **Project:** Text Generation with Transformers

## References
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [GPT-2 Model](https://huggingface.co/openai-community/gpt2)
- [Streamlit Documentation](https://docs.streamlit.io/)

## Author
**Aswini R I**

---

⭐ If you find this project useful, consider giving the repository a star!
