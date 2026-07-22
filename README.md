# OneFilePNGTuber

OneFilePNGTuber is a Windows-based PNGTuber application that uses:

* OpenSeeFace for real-time facial tracking
* Practical-RIFE for generating smooth transition frames
* PyTorch with CUDA acceleration
* rembg for automatic background removal
* PyQt6 for the user interface

All generated files are stored inside the `OUTPUT` folder. Original images inside `Input_Images` are not modified.

You can download the files here: https://github.com/pentestfunctions/pngtuber/releases/tag/V1
---


Only a few images are used 

<img width="930" height="891" alt="example_input_images" src="https://github.com/user-attachments/assets/f972c099-07ff-4db3-b288-efc4c5b89383" />

Normally this would create a gif like this:

<img width="480" height="480" alt="flat_animation" src="https://github.com/user-attachments/assets/f1c4cc50-d073-4056-9a96-b1c468294432" />

However by using RIFE we are able to add frames between each - just a few can make transitions smooth and tweaking those we can get different results. You can always add more intermediary made by AI or even have it fix broken faces.

<img width="480" height="480" alt="README_face_animation" src="https://github.com/user-attachments/assets/00fafa0f-d2b9-407e-b6bb-b2a3482df12d" />
<img width="480" height="480" alt="README_face_animation" src="https://github.com/user-attachments/assets/c0f63103-3668-4151-9b3e-973868fa48ab" />

## Requirements

Before continuing, make sure you have:

* Windows 10 or Windows 11
* A 64-bit installation of Python 3.11.9
* An NVIDIA GPU with a compatible driver
* PowerShell
* The complete `Assets` folder included with this project

Python 3.11.9 must already be installed before creating the virtual environment.

The `venv` command does not download Python or choose a different Python version. It creates an environment using the Python interpreter that runs the command.

---

## Project Structure

Your project should look similar to this:

```text
OneFilePNGTuber/
├── Assets/
│   ├── OpenSeeFace/
│   │   └── facetracker.exe
│   └── Practical-RIFE/
│       ├── model/
│       └── train_log/
├── Input_Images/
├── OUTPUT/
├── pngtuber.py
├── README.md
└── requirements.txt
```

The `OUTPUT` folder will be created automatically if it does not already exist.

---

# Step 1: Create the Virtual Environment

Open PowerShell inside the project folder.

For example:

```powershell
cd C:\Users\YourName\OneFilePNGTuber
```

## Option A: Use the Python launcher

If the Windows Python launcher is installed, run:

```powershell
py -3.11 -m venv OneFilePNGTuber
```

This may select any installed Python 3.11 patch version. Python 3.11.9 is recommended because it is the version used to test this project.

## Option B: Automatically locate Python 3.11.9

If the `py` command is unavailable or you are unsure which Python installation will be used, run this PowerShell command:

```powershell
$p=@("$env:LOCALAPPDATA\Programs\Python\Python311\python.exe","$env:ProgramFiles\Python311\python.exe","${env:ProgramFiles(x86)}\Python311\python.exe","$env:USERPROFILE\.pyenv\pyenv-win\versions\3.11.9\python.exe") | Where-Object { (Test-Path $_) -and ((& $_ --version 2>&1) -eq "Python 3.11.9") } | Select-Object -First 1; if ($p) { Write-Host "Using: $p"; & $p -m venv OneFilePNGTuber } else { Write-Error "Python 3.11.9 was not found. Install 64-bit Python 3.11.9 first." }
```

This checks several common Python installation locations, verifies that the interpreter is Python 3.11.9, and creates the virtual environment with it.

Do not use:

```powershell
python -3.11 -m venv OneFilePNGTuber
```

The `python` executable does not support `-3.11` as a version-selection option.

---

# Step 2: Activate the Environment

Run:

```powershell
.\OneFilePNGTuber\Scripts\Activate.ps1
```

Your PowerShell prompt should then begin with:

```text
(OneFilePNGTuber)
```

Verify the Python version:

```powershell
python --version
```

Expected result:

```text
Python 3.11.9
```

If PowerShell blocks the activation script, temporarily allow local scripts for the current PowerShell session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then activate the environment again:

```powershell
.\OneFilePNGTuber\Scripts\Activate.ps1
```

---

# Step 3: Upgrade the Python Installation Tools

With the virtual environment activated, run:

```powershell
python -m pip install --upgrade pip setuptools wheel
```

---

# Step 4: Install the Requirements

Install all packages listed in `requirements.txt`:

```powershell
python -m pip install --no-cache-dir -r .\requirements.txt
```

A compatible `requirements.txt` is:

```text
--extra-index-url https://download.pytorch.org/whl/cu126

torch==2.13.0+cu126
torchvision==0.28.0+cu126

numpy==2.4.6
pillow==12.2.0
PyQt6==6.11.0
opencv-python==4.11.0.86
tqdm==4.69.0
rembg[gpu]==2.0.77
```

The `--no-cache-dir` option belongs in the PowerShell installation command. Do not place it inside `requirements.txt`.

---

# Step 5: Verify PyTorch and CUDA

Before launching the application, verify that PyTorch can access your NVIDIA GPU:

```powershell
python -c "import torch; print('Torch:', torch.__version__); print('CUDA build:', torch.version.cuda); print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No GPU')"
```

A successful result should look similar to:

```text
Torch: 2.13.0+cu126
CUDA build: 12.6
CUDA available: True
GPU: NVIDIA GeForce RTX 3080
```

The GPU name will be different if you use another NVIDIA graphics card.

Do not start the application until this command completes successfully.

---

# Step 6: Create the Input Images

Use an AI image-generation or image-editing program to create the PNGTuber poses and expressions.

Always use `neutral.png` as the starting reference image and make controlled adjustments to it. Keeping the same character, framing, lighting, image dimensions, and general body position will produce smoother transitions.

The program automatically removes image backgrounds, so transparent source images are not required.

Place all source images inside:

```text
Input_Images
```

At minimum, the project requires:

```text
neutral.png
```

The application can run with only a subset of the supported images. It automatically generates transitions between the images that are currently available.

For the complete expression and movement set, create the following files:

```text
neutral.png

smile.png
smile_blink.png

head_tilt_back.png
head_tilt_back_blink.png
head_tilt_down.png
head_tilt_left.png
head_tilt_right.png

neutral_head_turn_left.png
slight_turn_left.png
slight_turn_left_blink.png
slight_turn_right.png
turn_left.png
turn_left_blink.png
turn_right.png
turn_right_blink.png

look_down_left.png
look_down_right.png
look_left.png
look_right.png
look_top_left.png
look_top_right.png

left_eye_wink.png
right_eye_wink.png
neutral_blink.png
squinting.png

scrunched_face.png
scrunch_left.png
scrunch_right.png

eyebrows_up.png
eyebrows_up_blink.png

a_mouth_shape.png
a_mouth_shape_blink.png
e_mouth_shape.png
e_mouth_shape_blink.png
i_mouth_shape.png
i_mouth_shape_blink.png
o_mouth_shape.png
o_mouth_shape_blink.png

mouth_open.png
slightly_open_mouth.png
slightly_open_mouth_blink.png
slightly_more_open_mouth.png
slightly_more_open_mouth_blink.png

tongue_out.png
```

Use lowercase filenames exactly as shown.

Some older filenames may still be recognized as aliases, including:

```text
eyebrows.png
MouthOpen.png
slightly_open.png
```

However, the canonical filenames are recommended:

```text
eyebrows_up.png
mouth_open.png
slightly_open_mouth.png
```

For every blink image, create the corresponding open-eye version whenever possible.

For example:

```text
a_mouth_shape.png
a_mouth_shape_blink.png
```

This allows the application to generate a direct transition between the open-eye and blink versions instead of routing the blink image through `neutral.png`.

---

# Step 7: Run OneFilePNGTuber

Make sure the virtual environment is active:

```powershell
.\OneFilePNGTuber\Scripts\Activate.ps1
```

Start the application:

```powershell
python .\pngtuber.py
```

During the first launch, the application may take some time to:

* Remove image backgrounds
* Normalize the source images
* Load Practical-RIFE
* Generate transition frames
* Build the image map
* Load OpenSeeFace
* Prepare the live avatar

Progress will be displayed in the PowerShell window.

A successful startup will include messages similar to:

```text
[PNGTuber] Practical-RIFE loaded from RIFE_HDv3.py on cuda.
[PNGTuber] Assets ready.
[PNGTuber] OpenSeeFace ready.
[PNGTuber] Avatar loaded.
```

---

# Generated Output

All generated files are stored under:

```text
OUTPUT
```

The output structure will look similar to:

```text
OUTPUT/
├── Faces/
│   ├── processed endpoint images
│   ├── generated RIFE transition frames
│   └── rife_asset_cache.json
├── face_calibration_openseeface.json
└── face_image_map.json
```

Do not place source images directly inside `OUTPUT`.

The application reads source artwork from:

```text
Input_Images
```

and writes generated or runtime files to:

```text
OUTPUT
```

Deleting `OUTPUT` forces the application to rebuild processed images and Practical-RIFE transition frames during the next launch.

Deleting individual source images from `Input_Images` reduces the number of available states and transition routes during the next rebuild.

---

# Running the Program Later

Each time you open a new PowerShell window:

```powershell
cd C:\Path\To\OneFilePNGTuber
.\OneFilePNGTuber\Scripts\Activate.ps1
python .\pngtuber.py
```

When finished, you can leave the virtual environment with:

```powershell
deactivate
```

---

# Troubleshooting

## The `py` command is not recognized

Use the Python 3.11.9 auto-detection command from Step 1.

## The environment uses Python 3.12

Delete the environment and recreate it with Python 3.11.9:

```powershell
deactivate
Remove-Item .\OneFilePNGTuber -Recurse -Force
```

Then use the auto-detection command from Step 1.

An existing virtual environment cannot be converted from Python 3.12 to Python 3.11.

## PowerShell will not activate the environment

Run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then:

```powershell
.\OneFilePNGTuber\Scripts\Activate.ps1
```

## CUDA reports `False`

Make sure:

* You have an NVIDIA GPU.
* Your NVIDIA driver is installed and current.
* The CUDA build of PyTorch was installed from `requirements.txt`.
* You activated the correct virtual environment before installing packages.

Check the active interpreter:

```powershell
python -c "import sys; print(sys.executable)"
```

It should point inside:

```text
OneFilePNGTuber\Scripts\python.exe
```

## Practical-RIFE reports a PyTorch error

Test PyTorch separately:

```powershell
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"
```

If this command fails, repair the PyTorch installation before starting the application.

## The first launch takes longer than later launches

This is expected.

The first launch may generate processed endpoint images and RIFE transition frames. Later launches reuse the generated cache unless source images have changed or `OUTPUT` has been deleted.

## The program regenerates everything

This occurs when:

* The `OUTPUT` folder was deleted
* Source images were added, removed, or modified
* The generated cache no longer matches the source files

## A blink transition routes through neutral

Add the matching open-eye image.

For example, instead of providing only:

```text
a_mouth_shape_blink.png
```

also provide:

```text
a_mouth_shape.png
```

This allows a direct transition between the two matching states.
