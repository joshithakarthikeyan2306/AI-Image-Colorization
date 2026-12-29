# AI Image Colorization using Deep Learning

An AI-powered image colorization project that transforms grayscale photographs into colour images using a pretrained deep learning model.

## Features
- Grayscale image processing
- LAB colour-space conversion
- AI-based colour prediction
- Automatic image reconstruction
- Downloadable colourized output

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Google Colab
- Pretrained Caffe model

## How It Works
1. Upload an input photograph.
2. Resize and preprocess the image.
3. Convert RGB into LAB colour space.
4. Extract the L (brightness) channel.
5. Use the pretrained AI model to predict a and b colour channels.
6. Combine the channels to reconstruct the colour image.
7. Save the final output.

## Project Output
The system generates a colourized version of the uploaded image.

## Applications
- Old photograph restoration
- Historical image enhancement
- Digital image processing
- Creative photography

## Conclusion
This project demonstrates the use of artificial intelligence and deep learning for automatic image colorization using Python and OpenCV.

## Project Results
### Original Image
![Original Image](original_image.png)

## AI Colorized Image
![AI Colorized Output](colorized_output.png)

The system successfully generates a colourized image from the original image from the original photograph using a pretrained AI model

## Author
Developed as an AI and image processing project.

## Project Demo

![AI Image Colorization Demo](project-demo.png)

## Project Structure

```text
AI-Image-Colorization/
│
├── README.md
├── requirements.txt
├── GenAI_Image_Colorization.ipynb
├── original_image.png
└── colorized_output.png
```

## Future Improvements
- Improve colour prediction accuracy.
- Support multiple image formats.
- Build a simple web interface.
- Enable batch image colorization.
