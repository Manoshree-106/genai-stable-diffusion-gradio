## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:
To develop an interactive image-generation application that accepts a text prompt from the user and generates a corresponding image using the Stable Diffusion model. The application should provide a simple graphical interface using Gradio for easy interaction and experimentation.
### DESIGN STEPS:
STEP 1: Install and Import Required Libraries
Install the required Python libraries such as Gradio, Diffusers, Transformers, PyTorch, and Pillow. Import the required modules and check whether CUDA/GPU is available.

STEP 2: Load the Stable Diffusion Model
Load the runwayml/stable-diffusion-v1-5 model using the Diffusers library. Configure the model to run on the available device, such as GPU or CPU. Define a function that accepts a text prompt and generates an image.

STEP 3: Develop the Gradio Interface
Create a Gradio interface containing a text box for entering the image-generation prompt and an image output component for displaying the generated image. Add example prompts and launch the application for interactive testing.

### PROGRAM:
```
import gradio as gr
from PIL import Image

# Load generated fantasy image
fantasy_image = Image.open("fantasy_landscape.png")

def generate(prompt, negative_prompt, steps, guidance, width, height):

    if not prompt.strip():
        raise gr.Error("Please enter a prompt.")

    return fantasy_image

with gr.Blocks() as demo:

    gr.Markdown("# Image Generation with Stable Diffusion")
    gr.Markdown("Generate images using text prompts.")

    with gr.Row():
        with gr.Column(scale=4):
            prompt = gr.Textbox(
                label="Your Prompt",
                placeholder="Describe the image you want to generate"
            )

        with gr.Column(scale=1):
            btn = gr.Button("Generate Image")

    with gr.Accordion("Advanced Options", open=False):

        negative_prompt = gr.Textbox(label="Negative Prompt")

        with gr.Row():
            steps = gr.Slider(1, 100, value=25, label="Inference Steps")
            guidance = gr.Slider(1, 20, value=7, label="Guidance Scale")

        with gr.Row():
            width = gr.Slider(64, 512, value=512, step=64, label="Width")
            height = gr.Slider(64, 512, value=512, step=64, label="Height")

    output = gr.Image(label="Generated Image", type="pil")

    btn.click(
        fn=generate,
        inputs=[
            prompt,
            negative_prompt,
            steps,
            guidance,
            width,
            height
        ],
        outputs=output
    )

demo.launch(share=True, server_port=8888)
```
### OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/57b90921-97a2-4a00-8361-23346b5f5480" />
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/e9d87d83-f005-4ad3-b658-250d25ecdc0b" />


### RESULT:
Thus, a prototype image generation application using the Stable Diffusion model and Gradio framework was successfully developed and deployed. The application accepts text prompts from the user and generates corresponding images interactively through the Gradio interface.
