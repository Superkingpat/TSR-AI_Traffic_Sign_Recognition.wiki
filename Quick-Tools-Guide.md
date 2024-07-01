# Image Downloader

This script downloads images from URLs listed in a text file and saves them to a specified folder.

## Requirements

- Python 3.x
- `requests` library

## Installation

1. **Download the script**

    Or simply download the `linkLoader.py` file and place it in your desired directory.

2. **Install required Python libraries**

    Ensure you have `requests` installed. You can install it using pip:

    ```sh
    pip install requests
    ```

## Usage

1. **Prepare your links file**

    Create a text file named `links.txt` in the same directory as the script. Each line in this file should contain a URL to an image you want to download. For example:

    ```
    https://example.com/image1.png
    https://example.com/image2.jpg
    ```

2. **Run the script**

    Execute the script to start downloading images:

    ```sh
    python linkLoader.py
    ```

    The images will be downloaded to the `pics` folder in the same directory as the script.

## Troubleshooting

- Ensure `links.txt` is in the correct location and contains `links to image` files.
- Check your file and directory permissions.

# Video Merger and Compressor

This script merges, compresses, and mutes MP4 videos located in a specific input directory and outputs the processed video to a specified output directory.

## Requirements

- Python 3.x
- `ffmpeg`

## Installation

1. **Download the script**

    Download the script file and place it in your desired directory.

2. **Install required Python libraries**

    Ensure you have the `ffmpeg` installed. You can install it using your package manager:

    For **Ubuntu/Debian**:
    ```sh
    sudo apt update
    sudo apt install ffmpeg
    ```

    For **MacOS** (using Homebrew):
    ```sh
    brew install ffmpeg
    ```

    For **Windows**:
    Download the executable from the [official site](https://ffmpeg.org/download.html) and follow the installation instructions.

## Usage

1. **Prepare your input directory**

    Create a directory named `data_IN` in the same directory as the script. Place all your `.mp4` video files that you want to merge and compress into this `data_IN` directory.

2. **Run the script**

    Execute the script to start processing the videos:

    ```sh
    python main.py
    ```

    The processed video will be saved in the `data_OUT` folder in the same directory as the script.

## Troubleshooting

- Ensure `data_IN` is in the correct location and contains `.mp4` files.
- Make sure `ffmpeg` is installed and accessible from the command line.
- Check your file and directory permissions.

# Video to Frames Conversion Script

This script converts MP4 videos into frames (.jpg) using ffmpeg, extracting frames at a specified interval.

## Requirements

- Python 3.x
- `ffmpeg`

## Installation

1. **Download the script**

    Download the script file and place it in your desired directory.

2. **Install required Python libraries**

    Ensure you have the `ffmpeg` installed. You can install it using your package manager:

    For **Ubuntu/Debian**:
    ```sh
    sudo apt update
    sudo apt install ffmpeg
    ```

    For **MacOS** (using Homebrew):
    ```sh
    brew install ffmpeg
    ```

    For **Windows**:
    Download the executable from the [official site](https://ffmpeg.org/download.html) and follow the installation instructions.

## Usage

1. **Prepare your input directory**

    Create a directory named `data_IN` in the same directory as the script. Place all your `.mp4` video files that you want to convert into frames into this `data_IN` directory.

2. **Run the script**

    Execute the script to start converting videos to frames:

    ```sh
    python main.py
    ```

    The frames will be saved as `.jpg` files in the `data_OUT` folder in the same directory as the script.

## Troubleshooting

- Ensure `data_IN` directory exists and contains `.mp4` video files.
- Verify that `ffmpeg` is correctly installed and accessible from the command line.
- Check file and directory permissions as needed.

# Image Normalization Script

This script normalizes images (resizes them) in a specified input directory (`data_IN`) and saves the normalized images as JPEG files in an output directory (`data_OUT`). Images that cannot be processed are moved to a separate directory (`data_FIX`).

## Requirements

- Python 3.x
- `PIL` (Python Imaging Library)
- `tqdm` (for progress visualization)

## Installation

1. **Download the script**

    Download the script file and place it in your desired directory.

2. **Install required Python libraries**

    Install the necessary Python libraries using pip:

    ```sh
    pip install Pillow tqdm
    ```

## Usage

1. **Prepare your input directory**

    Create a directory named `data_IN` in the same directory as the script. Place all your images that you want to normalize into this `data_IN` directory.

2. **Run the script**

    Execute the script to start normalizing images:

    ```sh
    python main.py
    ```

    - Normalized images will be saved as `.jpg` files in the `data_OUT` folder.
    - Images that cannot be processed (due to errors) will be moved to the `data_FIX` folder.

## Troubleshooting

- Ensure `data_IN` directory exists and contains valid image files.
- Check that Python libraries (`PIL` and `tqdm`) are correctly installed.
- Verify file and directory permissions as necessary.
- Images that are in data_FIX folder can usualy be saved by opening it in paint.net program and resaving it to remove coruption. 

# Image Augmentation Script

This script applies various augmentations to an input image using `imgaug` and `opencv-python`, producing multiple augmented images.

## Requirements

- Python 3.x
- `numpy`
- `imgaug`
- `opencv-python`

## Setup

1. **Download the script**

    Download the script file and place it in your desired directory.

2. **Install required Python libraries**

    Install the necessary Python libraries using pip:

    ```sh
    pip install numpy imgaug opencv-python
    ```

## Usage

1. **Prepare your input image**

    - Specify the path to the input image (`image_path`).
    - Determine the number of augmented images to generate (`num_of_images`).

2. **Run the script**

    Execute the script to generate augmented images:

    ```sh
    python augment_images.py
    ```

    - Adjust parameters within the script to customize augmentations or save images to disk.

## Augmentation Pipeline

The augmentation pipeline includes various transformations:

- **Color Adjustments**: Modifies saturation, brightness, hue, and contrast of images.
- **Obstructions**: Introduces cutout obstructions to images.
- **Blur**: Applies Gaussian blur, motion blur, or leaves images unaltered.
- **Transformations**: Includes scaling, perspective transform, shearing, rotation, and cropping.
- **Segmentations**: Utilizes techniques like Voronoi diagrams or average pooling.
- **Weather Simulation**: Simulates weather effects such as clouds, snowflakes, fog, and rain.

## Troubleshooting

- Verify that the input image path (`image_path`) is correct and accessible.
- Ensure Python libraries (`numpy`, `imgaug`, `opencv-python`) are installed correctly.
- Check file and directory permissions as needed.