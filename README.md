# MenisyGPT

# How to run MenisyGPT
## 1. Clone the repository:
    ```bash
    git clone https://github.com/Menisy2004/MenisyGPT.git
    ```

## 2. Navigate to the project directory:
    ```bash
    cd MenisyGPT
    ```

## 3. Add requirements to the project
    ```bash
    uv add -r reqs.txt
    rm -rf .venv reqs.txt
    uv export --no-hashes --format requirements-txt  > /tmp/reqs.txt
    uv pip install --system --break-system-packages --no-cache -r /tmp/reqs.txt
    rm /tmp/reqs.txt
    uv cache clean
    ```
    reqs. txt contain all required dependencies

## 4. Run the application
    ```bash
    python app.py
    ```