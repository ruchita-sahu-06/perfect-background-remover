



# Background Remover

A Python script that removes the background from an image using the `rembg` library and saves the output as a transparent PNG.

## Features


* Works with common image formats (JPEG, PNG, etc.).
* Saves the processed image to an `output` folder.
* Displays the result after processing.

## Requirements

* Python 3.7 or higher
* Required packages:

  * `rembg`
  * `Pillow`

## Installation

1. **Clone this repository:**

   ```bash
   git clone https://github.com/yourusername/background-remover.git
   cd background-remover
   ```

2. **(Optional) Create and activate a virtual environment:**

   ```bash
   python -m venv venv
   source venv/bin/activate     # macOS/Linux
   venv\Scripts\activate        # Windows
   ```

3. **Install dependencies:**

   ```bash
   pip install rembg Pillow
   ```

## Usage

1. **Run the script:**

   ```bash
   python main.py
   ```

2. **Enter the full image path** when prompted.
   Example:

   ```
   Enter full path of the image you want to remove background from:
   > "C:\Users\YourName\Pictures\photo.jpg"
   ```

3. The script will:

   * Remove the background from the selected image.
   * Save the result in the `output` folder as `<filename>_no_bg.png`.
   * Display the processed image.

## Example

Input image:

```
input/photo.jpg
```

Output image:

```
output/photo_no_bg.png
```

## Folder Structure

```
background-remover/
│
├── main.py
├── README.md
└── output/
```


