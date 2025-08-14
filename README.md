# SQLqueryBuilder

**SQLqueryBuilder** is a Streamlit app that helps researchers and data scientists build SQL queries against clinical data models like **i2b2** and **OMOP**.  

**Note:** This is a **beta version**, intended primarily for **teaching and training purposes**. The generated queries may require adaptation to your specific database environment before use.  

## Features
- 🔍 **Interactive Cohort Builder** – select tables, columns, and filters to design cohorts.  
- 🤖 **AI-powered natural language to SQL generator** – write questions in plain English and get example SQL queries.  
- 📖 **Explanations & examples** – clear step-by-step SQL explanations, example input/output tables, and equivalent R DBI commands.  

## Requirements
- Python **3.9+**  
- [Streamlit](https://streamlit.io/)  
- [Pandas](https://pandas.pydata.org/)  
- [OpenAI Python SDK](https://pypi.org/project/openai/)  
- [sqlparse](https://pypi.org/project/sqlparse/)  
- [gspread](https://pypi.org/project/gspread/) and Google API credentials (if logging to Google Sheets is enabled)  

## License
This project is licensed under the **MIT License**.  
See the [LICENSE](LICENSE) file for full license text.  

## Disclaimer
This tool is provided for educational and training purposes only.

