# Olympic Analysis 🏅

An interactive Streamlit web application for exploring and analyzing Olympic Games data from 1896 onwards till 2016. This project provides comprehensive insights into medal tallies, athlete performance, country statistics, and historical Olympic trends.

## Features

- **Medal Tally**: View medal counts by year and country
- **Overall Analysis**: Explore general statistics and trends across all Olympic Games
- **Country-wise Analysis**: Analyze performance metrics for specific countries over time
- **Athlete-wise Analysis**: Discover top-performing athletes and their achievements

## Project Structure

```
Olympic-Analysis-Project/
├── app.py                  # Main Streamlit application
├── preprocessor.py         # Data preprocessing and cleaning
├── helper.py               # Utility functions for analysis
├── athlete_events.csv      # Olympic athlete and event data
├── noc_regions.csv         # Country/NOC region mappings
├── requirements.txt        # Python dependencies
├── Procfile                # Deployment configuration
├── setup.sh                # Setup script
└── README.md              # Project documentation
```

## Prerequisites

- Python 3.7+
- pip (Python package installer)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Olympic-Analysis-Project.git
   cd Olympic-Analysis-Project
   ```

2. **Create a virtual environment** (optional but recommended)
   ```bash
   # On Windows
   python -m venv myenv
   myenv\Scripts\activate
   
   # On macOS/Linux
   python3 -m venv myenv
   source myenv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your browser at `http://localhost:8501`

### Navigation

- Use the **sidebar menu** to select different analysis views
- Choose specific years and countries to filter data
- Interact with visualizations to explore trends and patterns

## Data Sources

- **athlete_events.csv**: Contains Olympic athlete participation and medal data
- **noc_regions.csv**: Contains country and NOC (National Olympic Committee) region mappings

## Technologies Used

- **Streamlit**: Web app framework
- **Pandas**: Data manipulation and analysis
- **Plotly**: Interactive visualizations
- **Matplotlib & Seaborn**: Statistical visualizations
- **Python**: Programming language

## Deployment

This project can be deployed on platforms like Heroku using the provided `Procfile`:

```bash
git push heroku main
```

## Project Scripts

- **preprocessor.py**: Handles data cleaning and transformation
- **helper.py**: Contains helper functions for data analysis and visualization
- **setup.sh**: Initialization script for deployment environments

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License. See the LICENSE file for details.

## Author

Your Name / Your GitHub Username

## Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

**Happy analyzing! 🏆**
