# SAP HANA Data Analysis with AI

A powerful Streamlit application that integrates SAP HANA databases with AI-powered data analysis using LLM (Large Language Models). This application allows you to connect to SAP HANA, explore tables, analyze data with AI insights, generate SQL queries using natural language, and create interactive visualizations.

## Features

- 🔗 **SAP HANA Integration**: Seamless connection to SAP HANA databases
- 🤖 **AI-Powered Analysis**: Intelligent table analysis using GPT-4.1 via SAP AI Core
- 💬 **Natural Language Queries**: Generate SQL queries from plain English questions
- 📊 **Interactive Visualizations**: Create charts and graphs with Plotly
- 🔍 **Data Exploration**: Browse tables, schemas, and data structure
- 📈 **Data Quality Insights**: Automated data quality assessment

## Prerequisites

- Python 3.8 or higher
- Access to SAP HANA database
- SAP AI Core access with Gen AI Hub setup
- Valid credentials for both HANA and AI services

## Installation

1. **Clone or download the project files**
   ```bash
   git clone <your-repo-url>
   cd <project-directory>
   ```

2. **Install required dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

### 1. SAP HANA Credentials

Create a `.env` file in the root directory of the project with your SAP HANA credentials:

```env
# SAP HANA Database Configuration
HANA_ADDRESS=your-hana-server.com
HANA_PORT=443
HANA_USER=your-username
HANA_PASSWORD=your-password
HANA_ENCRYPT=True
```

**Configuration Parameters:**
- `HANA_ADDRESS`: Your SAP HANA server address (without protocol)
- `HANA_PORT`: Port number (typically 443 for cloud instances)
- `HANA_USER`: Your HANA database username
- `HANA_PASSWORD`: Your HANA database password
- `HANA_ENCRYPT`: Set to `True` for encrypted connections (recommended)

### 2. SAP AI Core Configuration

The application uses SAP AI Core with Gen AI Hub. Make sure you have:
- Valid SAP AI Core subscription
- Gen AI Hub configured and accessible
- Proper authentication tokens set up

The AI configuration is handled automatically through the `sap-ai-sdk-gen` package.

## Running the Application

1. **Start the Streamlit application**
   ```bash
   streamlit run app.py
   ```

2. **Access the application**
   - The application will automatically open in your default browser
   - Default URL: `http://localhost:8501`

3. **Connect to HANA**
   - Use the sidebar to connect to your SAP HANA database
   - The connection uses credentials from your `.env` file

## Application Structure

### Main Components

- **`app.py`**: Main Streamlit application with AI integration
- **`hana.py`**: SAP HANA connection module and database operations
- **`requirements.txt`**: Python dependencies
- **`.env`**: Configuration file (create this with your credentials)

### Application Tabs

#### 📊 Tables Overview
- **Browse Database**: View all available tables and schemas
- **Filter by Schema**: Focus on specific database schemas
- **Load Tables**: Select and load tables for analysis (with row limits)
- **Table Information**: See table structure, types, and metadata

#### 🔍 Table Analysis
- **AI-Powered Insights**: Get intelligent analysis of your data including:
  - Data summary and content description
  - Data quality assessment
  - Business use case suggestions
  - Pattern detection and anomaly identification
  - Recommendations for further analysis
- **Data Preview**: View sample data and column information
- **Statistical Overview**: Basic statistics for numeric columns

#### 💬 AI Query Assistant
- **Natural Language Queries**: Ask questions about your data in plain English
- **Automatic SQL Generation**: AI generates appropriate SQL queries
- **Query Execution**: Automatically runs generated queries
- **Results Display**: Shows query results in interactive tables

**Example Questions:**
- "What are the top 10 products by sales?"
- "Show me the average age by department"
- "Find customers with the highest order values"
- "What's the distribution of sales by region?"

#### 📈 Data Visualization
- **Interactive Charts**: Create various chart types:
  - Histograms for distribution analysis
  - Box plots for outlier detection
  - Correlation heatmaps for relationship analysis
  - Scatter plots for variable relationships
- **Data Quality Visualization**: Missing data analysis
- **Statistical Summaries**: Descriptive statistics for numeric data

## Usage Workflow

1. **Start the Application**
   ```bash
   streamlit run app.py
   ```

2. **Connect to HANA**
   - Click "Connect to HANA" in the sidebar
   - Wait for successful connection confirmation

3. **Explore Tables**
   - Go to "Tables Overview" tab
   - Click "Load Tables" to see available tables
   - Select tables you want to analyze
   - Click "Load Selected Tables"

4. **Analyze Data**
   - Switch to "Table Analysis" tab
   - Select a loaded table
   - Click "🤖 Analyze with AI" for intelligent insights

5. **Query Data**
   - Use "AI Query Assistant" tab
   - Select a table and ask questions in natural language
   - Review generated SQL and results

6. **Visualize Data**
   - Go to "Data Visualization" tab
   - Select a table and choose visualization types
   - Explore interactive charts and statistics

## Troubleshooting

### Common Issues

**Connection Failed**
- Verify HANA credentials in `.env` file
- Check network connectivity to HANA server
- Ensure port 443 (or your specified port) is accessible
- Verify username and password are correct

**AI Features Not Working**
- Confirm SAP AI Core access and subscriptions
- Check Gen AI Hub configuration
- Verify authentication tokens are valid

**Performance Issues**
- Reduce row limits when loading large tables
- Load fewer tables simultaneously
- Consider filtering data by schema

**Missing Dependencies**
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Error Messages

- **"HANA credentials missing in .env file"**: Create or check your `.env` file
- **"No active connection"**: Connect to HANA first using the sidebar
- **"Query executed but returned no results"**: Your query might need adjustment

## Security Notes

- Keep your `.env` file secure and never commit it to version control
- Use strong passwords for HANA access
- Consider using encrypted connections (HANA_ENCRYPT=True)
- Regularly rotate database credentials

## Support

For issues related to:
- **SAP HANA Connection**: Check HANA documentation and network settings
- **AI Features**: Verify SAP AI Core setup and permissions
- **Application Bugs**: Check console logs and error messages

## License

This project is provided as-is for educational and development purposes.
