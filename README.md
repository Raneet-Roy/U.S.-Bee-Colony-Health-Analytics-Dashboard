# Bee Colony Impact Dashboard with Dash

This project is an interactive web dashboard built using **Dash**, **Plotly**, and **Pandas**. It visualizes the percentage of bee colonies impacted by **Varroa mites** across different U.S. states for selected years.

## Features

- Interactive **year selection dropdown**
- U.S. **choropleth map visualization**
- Displays the percentage of bee colonies affected by **Varroa mites**
- Built with **Dash callback functionality** for dynamic updates

## Dataset

The dataset is loaded directly from a public GitHub CSV file:

- Source: `intro_bees.csv`

It contains information about:
- State
- ANSI code
- Cause affecting bee colonies
- Year
- State code
- Percentage of colonies impacted

## Technologies Used

- Python
- Pandas
- Dash
- Plotly Express
- Plotly Graph Objects

## Installation

Clone the repository and install the required dependencies.

```bash
pip install pandas plotly dash
```

## How to Run

Run the Python script:

```bash
python bees.py
```

Once the server starts, open your browser and go to:

```bash
http://127.0.0.1:8050/
```

