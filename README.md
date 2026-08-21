# End-to-End-Python-Based-Dynamic-Freight-Pricing-Risk-Simulation-Engine
🚚 Dynamic Freight Pricing & Risk Simulation Engine
📌 Project Overview
This project is an end-to-end Python-based engine designed to automate freight cost estimation and risk simulation for logistics operations. By leveraging a relational SQLite database and dynamic pricing logic, the system processes routes, cargo specifications, fuel surcharges (FSC), and market volatility to provide accurate cost projections and risk buffers.
🛠️ Technical Stack & Architecture
Language: Python
Database: SQLite (Relational structure for Rota, Cost Matrix, and Surcharges)
Data Manipulation: Pandas (DataFrame-based computation engine)
Visualization: Matplotlib (Advanced financial risk and cost spread analysis)
Reporting: Excel (OpenPyXL for structured data output)
🗄️ Database Schema
The engine relies on a normalized relational architecture:
Routes: Manages geographical data and transportation modes (LTL/FTL).
Cost_Matrix: Defines weight-based base cost ranges per route.
Surcharges: Stores fuel surcharges, fragility multipliers, and market buffer margins.
📊 Sample Simulation Results
The engine processes shipment data (e.g., İskenderun to Hamburg, 4500 kg LTL, Fragile Cargo) to produce the following output:
Route: İskenderun -> Hamburg (LTL)
Chargeable Weight: 4500.0 kg
Estimated Navlun: 568 – 1523 EUR
Volatility Buffer Band (±30%): 397 – 1980 EUR
📈 Financial Visualization
The system generates a horizontal bar chart visualizing the gap between standard estimated navlun and the projected market volatility buffer, facilitating data-driven decision-making for logistics managers.
