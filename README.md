# Image color palette generator

Upload a photo and see **10 representative colors** alongside the original image. Each swatch includes a hex code you can reuse in a design or a CSS stylesheet.

[View the Python code](app.py) · [View the templates](templates/)

## From pixels to a palette

1. **Upload.** Flask-WTF handles the form. Werkzeug normalizes the filename before the app saves the image in the local `uploads/` directory.
2. **Represent each pixel.** Pillow converts the image to RGB. NumPy reshapes it into a table with one row per pixel and three columns for red, green and blue.
3. **Group similar colors.** Scikit-learn's K-means algorithm groups the pixels into ten clusters. Each cluster center represents the average color of its group.
4. **Display the result.** The app rounds the RGB values and formats them as hex codes. For example, `(32, 128, 192)` becomes `#2080c0`.

## Run locally

From the project directory, activate a Python virtual environment and run the following commands.

```bash
python -m pip install Flask Flask-WTF Pillow numpy scikit-learn
python app.py
```

Open the local URL printed by Flask, choose a small JPG or PNG and select **Upload**. The app creates the upload directory on startup and keeps uploaded files there.

## Limitations

K-means processes every pixel, so larger images take longer. The cluster centers can vary between runs, and images with fewer than ten distinct colors may produce repeated swatches.

This is a local development demo. Use sample images and keep the server local. The app uses Flask's debug mode and a development secret key.
