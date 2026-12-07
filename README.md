# SmartStock Pro

**SmartStock Pro** is a Streamlit inventory dashboard for monitoring stock, managing product quantities, and viewing a simple customer-engagement risk indicator.

> **Recommended project name:** SmartStock Pro — Inventory & Business Intelligence Dashboard
> **Recommended repository name:** `smartstock-pro`

## Features

- **Business dashboard:** SKU count, total units, low-stock alerts (5 units or fewer), inventory charts, and a stock table.
- **Inventory control:** create products, adjust quantities without allowing negative stock, and delete products.
- **Customer churn indicator:** a simple rule-based estimate calculated as `100 - engagement score`. This is not a trained prediction model.
- **Appwrite database:** stores product names and current stock quantities.

## Technology

- Python and [Streamlit](https://streamlit.io/)
- [Appwrite](https://appwrite.io/) for persistence
- [Pandas](https://pandas.pydata.org/) and [Plotly Express](https://plotly.com/python/plotly-express/) for data and charts

## Run locally

1. Install Python 3.9 or later and the project dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Create an Appwrite project, database, and collection. The collection needs:

   | Attribute | Type |
   |---|---|
   | `item_name` | String |
   | `current_stock` | Integer |

   Create an API key with only the permissions needed to list, create, update, and delete documents in this collection.

3. Create `.streamlit/secrets.toml` in the project directory:

   ```toml
   APPWRITE_ENDPOINT = "https://fra.cloud.appwrite.io/v1"
   APPWRITE_PROJECT_ID = "your-project-id"
   APPWRITE_API_KEY = "your-api-key"
   APPWRITE_DB_ID = "your-database-id"
   APPWRITE_COLL_ID = "your-collection-id"
   ```

4. Start the dashboard:

   ```bash
   streamlit run app.py
   ```

For Streamlit Community Cloud, add the same settings in the app's **Settings → Secrets**.

## Security notes

- Never commit `.streamlit/secrets.toml` or put API keys in source code. The app reads its Appwrite configuration from Streamlit secrets.
- **Rotate any Appwrite API key that has previously been committed or shared.** Removing a key from the latest version does not remove it from Git history.
- The app does not currently have user authentication. Anyone with access to the running app can change or delete inventory records; do not expose it publicly with real data until access controls are in place.

## Current limitations

- Inventory loading uses Appwrite's default page size, so large collections may need pagination.
- Low stock is currently defined as five or fewer units.
- The churn indicator is a demonstration heuristic, not machine learning or a validated business prediction.
