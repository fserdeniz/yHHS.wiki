# Installation

To run the `yHHS` project, you need to set up a Python virtual environment and install the required dependencies.

## Prerequisites

- Python 3.10 or higher.

## Setup Steps

1.  **Clone the repository**:

    ```bash
    git clone <repository-url>
    cd yHHS
    ```

2.  **Create a Python virtual environment**:

    It is highly recommended to use a virtual environment to manage project dependencies. The suggested name is `yHHS_env`.

    ```bash
    python3 -m venv yHHS_env
    ```

3.  **Activate the virtual environment**:

    -   On macOS and Linux:
        ```bash
        source yHHS_env/bin/activate
        ```
    -   On Windows:
        ```bash
        .\yHHS_env\Scripts\activate
        ```

4.  **Install the required packages**:

    All dependencies are listed in the `requirements.txt` file.

    ```bash
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

5.  **(Optional) Register the Jupyter Kernel**:

    To make the virtual environment's kernel available in Jupyter, run the following command:

    ```bash
    python -m ipykernel install --user --name=yHHS_env --display-name "Python (yHHS_env)"
    ```

After completing these steps, your environment is ready for running the analysis.

---

**Previous: [Home](Home)** | **Next: [Data Format](Data-Format)**
