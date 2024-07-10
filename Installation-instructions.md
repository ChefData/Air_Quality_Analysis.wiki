Follow these instructions to set up and install the project on your local machine.

> [!Prerequisites]
> Make sure you have the following installed:
>
> - A Code editor such as Visual Studio Code
> - Conda (optional but recommended)
> - pip (Python package installer)

## Clone Repository

Clone the repository to your local machine using the following:

```bash
git clone https://github.com/ChefData/Air_Quality_Analysis.git
cd Air_Quality_Analysis
```

## Environment Setup

The repository supplies a Conda environment configuration to streamline dependency management, enhance reproducibility, isolate dependencies, facilitate environment sharing, and simplify setup for collaborators or users.

1. Import the conda environment from the supplied YAML file

    ```bash
    conda env create -f env.yaml
    ```

2. Activate the conda virtual environment:
    - On Windows:

        ```bash
        activate Digital_Futures_Learning
        ```

    - On macOS and Linux:

        ```bash
        conda activate Digital_Futures_Learning
        ```

3. Install Dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Credential Setup

This project utilises environment variables for a cleaner separation of configuration from application logic, making the code easier to read and maintain. The environment variables contain sensitive information like passwords, API keys, and access tokens. Storing this sensitive information as environment variables, which is ignored in version control using .gitignore, helps to keep this sensitive information out of the public repository, reducing the risk of accidentally exposing sensitive data to unauthorised users.

You must set up three files to help simplify configuration management and enhance security:

1. The database credentials file (`db_creds_file`) should be a YAML file containing the following keys:

    ```yaml
    DRIVER: your_database_driver
    HOST: your_database_host
    USER: your_database_user
    PASSWORD: your_database_password
    DATABASE: your_database_name
    PORT: your_database_port
    ```

2. Create a `.env` file in the root directory with the following environment variables:

    ```env
    api_url="https://api.openaq.org/v2/latest"
    creds_path="path_to_your_db_creds_file"
    ```

3. Create a directory called `.streamlit` with a TOML file `secrets.toml` containing the following keys:

    ```toml
    DRIVER = 'your_database_driver'
    HOST = 'your_database_host'
    DBUSER = 'your_database_user'
    PASSWORD = 'your_database_password'
    DATABASE = 'your_database_name'
    PORT = 'your_database_port'
    ```

## Data processing

To run the data processing and loading script, use the following command:

```sh
python main.py
```

This will fetch, process, and load the latest air quality data into the PostgreSQL database.

## Running the application

1. **Run the Application:**

   ```bash
   streamlit run streamlit_app.py
   ```

2. **Open your web browser and go to `http://localhost:8501` to view the application.**
