# 1. Requirements

- Windows 10 or Windows 11
- Python 3.12 (64-bit) installed
- Internet connection
- Write access to the C: drive

# 2. Extracting the Project

Download the project ZIP file and extract it to a regular folder.

# 3. Running the Project

Run the following file:

`START_CITYPLUSAI_WINDOWS.bat`

On the first launch, the program will automatically:

- Create a Python virtual environment.
- Install the required libraries.
- Create the Runtime folder at `C:\CityPlusAI_Runtime`.
- Check the METRAQ 2024 dataset.
- Ask for permission to download the dataset if necessary.
- Set up the SQLite database.
- Launch the Backend and website.

# 4. Accessing the Website

After a successful launch, your browser will open automatically.

The default website address is:

`http://127.0.0.1:5587`

If this port is already in use, the program will automatically select another port. The exact address will be displayed in the launch window.

# 5. Stopping the Program

To shut down both the website and the Backend, press `Ctrl + C` in the main launch window.

# Important Notes

- During the first launch, installing libraries and downloading the dataset may take some time.
- The METRAQ dataset contains data from 2024 and does not provide live sensor data.
- The `city_plus_Ai.ipynb` file contains the project's machine learning experiments and analysis.

— The Winner Team
