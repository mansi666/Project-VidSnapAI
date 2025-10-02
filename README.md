# AI Reel Generator-

A Flask-based web application that automatically generates short video reels from user-uploaded images and a text description. The project uses an AI-powered text-to-speech engine for narration and FFmpeg for robust video processing.
 demo of your project.)*

## Features

-   **Simple Web Interface**: Easily upload images and enter text through a user-friendly web UI.
-   **AI-Powered Narration**: Leverages the ElevenLabs API to convert your text description into high-quality, natural-sounding audio.
-   **Asynchronous Background Processing**: User uploads are handled by a separate background script, preventing the web server from blocking and ensuring a smooth user experience.
-   **Automatic Video Formatting**: Automatically scales and pads images to the standard vertical reel format (1080x1920) with a black background.
-   **Reel Gallery**: A dedicated page to view all the generated reels.

## How It Works

The application operates in two main parts:

1.  **The Flask Web Server (`main.py`)**:
    * Presents the user with a form to upload multiple images and provide a text script for narration.
    * When the form is submitted, it creates a unique directory (using UUID) inside the `user_uploads` folder.
    * It saves the uploaded images, the narration script as `desc.txt`, and an `input.txt` file formatted for FFmpeg's concat function.

2.  **The Background Processor (`generate_process.py`)**:
    * This script runs independently in a continuous loop.
    * It scans the `user_uploads` directory for new folders that have not yet been processed (checking against `done.txt`).
    * For each new folder, it performs two key steps:
        1.  **Text-to-Audio**: It reads `desc.txt` and uses the `text_to_audio.py` module to call the ElevenLabs API, generating an `audio.mp3` file.
        2.  **Video Creation**: It executes an FFmpeg command to stitch the images together (using `input.txt`), merge them with `audio.mp3`, and format the final video. The output is saved as an MP4 file in the `static/reels` directory.
    * Once a folder is processed, its name is added to `done.txt` to prevent reprocessing.

## Tech Stack

-   **Backend**: Python, Flask
-   **Video Processing**: FFmpeg
-   **AI Text-to-Speech**: ElevenLabs API
-   **Frontend**: HTML/CSS (via Flask Templates)

## Setup and Installation

### Prerequisites

-   Python 3.7+
-   FFmpeg
-   An API Key from [ElevenLabs](https://elevenlabs.io/)

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/mansi666/Project-VidSnapAI.git
    cd Project-VidSnapAI
    ```

2.  **Create and activate a virtual environment (recommended):**
    ```bash
    python -m venv venv
    # On Windows
    venv\Scripts\activate
    # On macOS/Linux
    source venv/bin/activate
    ```

3.  **Install Python dependencies:**
    Create a `requirements.txt` file with the following content:
    ```
    Flask
    elevenlabs
    ```
    Then, install them:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure API Key:**
    Create a file named `config.py` in the root directory and add your ElevenLabs API key:
    ```python
    # config.py
    ELEVENLABS_API_KEY = "YOUR_ELEVENLABS_API_KEY_HERE"
    ```

5.  **Create necessary directories and files:**
    ```bash
    # Create folders for user uploads and final reels
    mkdir -p user_uploads static/reels

    # Create the log file for the processing script
    touch done.txt
    ```

## How to Run

You need to run the Flask web server and the background processor in two separate terminal windows.

1.  **Terminal 1: Start the Flask Web Server**
    ```bash
    python main.py
    ```
    This will start the web application, typically accessible at `http://127.0.0.1:5000`.

2.  **Terminal 2: Start the Background Processor**
    ```bash
    python generate_process.py
    ```
    This script will start monitoring the `user_uploads` folder for new jobs to process.

## Usage

1.  Open your web browser and navigate to `http://127.0.0.1:5000`.
2.  Click on the "Create" link.
3.  Upload one or more images (`.png`, `.jpg`, `.jpeg`).
4.  Type the text you want for the voiceover in the text area.
5.  Click "Submit".
6.  Wait for the background processor to create your video. You can check its progress in the terminal running `generate_process.py`.
7.  Once finished, navigate to the "Gallery" page to see your generated reel.

## Project Structure
├── main.py                # Flask web server for handling user requests
├── generate_process.py      # Background script for video processing
├── text_to_audio.py       # Module for ElevenLabs Text-to-Speech API
├── config.py              # Stores API keys and other configurations
├── requirements.txt         # Python dependencies
├── done.txt               # Log file for processed jobs
├── static/
│   └── reels/             # Directory where final MP4 reels are stored
├── templates/
│   ├── index.html
│   ├── create.html
│   └── gallery.html
└── user_uploads/          # Temporary storage for images, text, and audio


## License

This project is licensed under the MIT License.
