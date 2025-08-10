# langchain-synthetic_data_tutorial

## 📌 Project Description
This project follows a tutorial on how to use **LangChain**, **OpenAI**, and **Pandas** to **automate data analysis**.  
The tutorial is implemented in **Python** using a **Jupyter Notebook** and demonstrates how to build a LangChain tool that automatically generates Pandas code to analyze CSV data.  

---

## 🚀 Features
- **LangChain Integration with OpenAI** – Leverage OpenAI models via LangChain to process and interpret data.
- **Data Loading with Pandas** – Load CSV files and prepare them for automated analysis.
- **Custom LangChain Tool Creation** – Generate Pandas code dynamically using OpenAI.
- **Automation via LangChain Chain** – Combine tools into a chain for end-to-end automated analysis.

---

## 🛠️ Technologies Used
- [LangChain](https://www.langchain.com/)
- [OpenAI API](https://platform.openai.com/)
- [Pandas](https://pandas.pydata.org/)
- [Jupyter Notebook](https://jupyter.org/)

---

## 📦 Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/keanaido19/langchain-synthetic_data_tutorial.git
    cd langchain-synthetic_data_tutorial
    ```
2. **Create a virtual environment**
    ```bash
    python -m venv venv
    source venv/bin/activate   # Mac/Linux
    venv\Scripts\activate      # Windows
    ```
3. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```
---

## ⚙️ Configuration

1. **Create a ```.env``` file in the project root:**
    ```dotenv
    OPENAI_API_KEY=your_api_key_here
    ```

2. **You can obtain an API key from the [OpenAI dashboard](https://platform.openai.com/account/api-keys).**

---

## 🚀 Usage

1. **Launch Jupyter Notebook**
    ```bash
    jupyter notebook
    ```
2. **Open the tutorial notebook:**
    ```
   langchain_synthetic_data_tutorial.ipynb
   ```
3. **Follow the steps in the notebook to:**
    * Load a CSV file.

    * Generate Pandas code via OpenAI.

    * Automate the analysis with LangChain.