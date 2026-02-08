# 🏏 IPL Data Analysis - Exploratory Data Analysis (EDA)

A comprehensive exploratory data analysis of Indian Premier League (IPL) cricket data, covering team performance, player statistics, venue analysis, and match dynamics.

---

## 📋 Project Overview

This project provides an in-depth analysis of IPL cricket data spanning multiple seasons (till 2025). It examines match records, delivery-level statistics, and player performances to uncover patterns and insights about the league.

### Key Objectives
- ✅ Analyze team performance and success metrics
- ✅ Identify top-performing players (batsmen, bowlers, fielders)
- ✅ Understand match dynamics and venue characteristics
- ✅ Explore over-by-over trends and match strategies
- ✅ Provide actionable insights for teams and stakeholders

---

## 📁 Project Structure

```
IPL data Analysis/
├── data_Set/
│   ├── matches.csv          # Match-level data (teams, venues, results, etc.)
│   └── deliveries.csv       # Ball-by-ball delivery data (260,920 records)
├── Eda_Analysis/
│   └── eda.ipynb            # Main analysis notebook with visualizations
└── README.md                # This file
```

---

## 📊 Dataset Description

### Matches Dataset
Contains match-level information:
- **id**: Match identifier
- **season**: IPL season year
- **date**: Match date
- **team1, team2**: Teams playing
- **toss_winner**: Team winning the coin toss
- **toss_decision**: bat or field (chosen by toss winner)
- **winner**: Match victor
- **venue**: Stadium name
- **city**: City location
- **method**: Match conclusion method (normal or D/L)

**Records**: Multiple seasons of matches

### Deliveries Dataset
Contains ball-by-ball information:
- **match_id**: Reference to match
- **inning**: Inning number (1 or 2)
- **over**: Over number (0-19)
- **ball**: Ball number within over (0-5)
- **batting_team**: Team batting
- **bowling_team**: Team bowling
- **batter**: Batsman playing
- **bowler**: Bowler bowling
- **batsman_runs**: Runs scored by batsman
- **extra_runs**: Extra runs (wides, no-balls)
- **total_runs**: Total runs in the delivery
- **is_wicket**: Whether a wicket fell (1 or 0)
- **dismissal_kind**: Type of dismissal
- **fielder**: Fielder involved in dismissal

**Records**: 260,920 deliveries

---

## 🔧 Data Cleaning Applied

The analysis includes comprehensive data cleaning:

| Issue | Solution |
|-------|----------|
| Team name inconsistency | Standardized "Rising Pune Supergiants" → "Rising Pune Supergiant" |
| Royal Challengers naming | Standardized "Royal Challengers Bengaluru" → "Royal Challengers Bangalore" |
| Missing city values | Filled 8 null values with "Unknown" |
| Missing method values | Filled with "Non D/L" |
| Fielder column formatting | Removed carriage returns (\r) and converted "NA" strings to NaN |

---

## 📈 Analysis Sections

### 1. **Team Performance Analysis**
- Success rate by team
- Championship wins distribution
- Team consistency metrics

### 2. **Batting Performance**
- Top 10 run-scorers (all-time)
- Best individual match performances
- Strike rate analysis
- Batting trends by over

### 3. **Bowling Analysis**
- Top 10 wicket-takers
- Best bowling performances in matches
- Dismissal method distribution
- Bowler economy and consistency

### 4. **Fielding Excellence**
- Top 10 fielders by catches/run-outs
- **Key Finding**: MS Dhoni leads with 220 catches/run-outs
- Wicket-keeper impact on team performance

### 5. **Venue & Match Analysis**
- Top 10 cities hosting IPL matches
- Toss decision impact
- Home advantage analysis
- D/L method vs normal conclusions

### 6. **Over-by-Over Dynamics**
- Runs distribution across overs
- Wicket patterns
- Extra runs trend
- Power-play vs middle vs death over analysis

---

## 📊 Key Findings

### 🏆 Team Performance
- Success rates vary from 30% to 60%+ across teams
- Multiple teams capable of winning championships
- Competitive balance maintained throughout league

### 🏃‍♂️ Top Batsmen
- Cumulative run-scorers demonstrate consistency over years
- Strike rates range from 120-150+ for aggressive players
- Anchor players maintain 100-120 strike rates

### 🎯 Top Bowlers
- Leading wicket-takers have taken 100+ wickets
- Death bowling highly specialized skill
- Consistency separates elite from good bowlers

### 🛡️ Top Fielders
1. **MS Dhoni** - 220 catches/run-outs
2. **KD Karthik** - 199
3. **AB de Villiers** - 141
4. **RV Uthappa** - 133
5. **WP Saha** - 131

### 🏟️ Venue Insights
- Major metros host majority of matches
- Consistent venues across seasons
- Pitch conditions vary significantly

### 📈 Match Dynamics
- Teams prefer to **bat first** after winning toss
- Power-play aggression balanced by risk
- Death overs most volatile period
- Extra runs critical in close matches

---

## 🚀 How to Use

### Prerequisites
```bash
Python 3.7+
Libraries: pandas, numpy, matplotlib, seaborn
```

### Installation
```bash
# Install required packages
pip install pandas numpy matplotlib seaborn
```

### Running the Analysis
1. Open `Eda_Analysis/eda.ipynb` in Jupyter Notebook
2. Ensure data files are in `data_Set/` directory
3. Run cells sequentially from top to bottom
4. Visualizations will display inline

### Expected Runtime
- Full notebook execution: ~2-3 minutes
- All visualizations and analyses complete

---

## 📊 Visualizations Included

The notebook contains **15+ visualizations**:

1. ✅ **Team Success Rate** - Bar chart
2. ✅ **Most Title Wins** - Bar chart
3. ✅ **Top 10 Batsmen** - Bar chart with runs
4. ✅ **Best Individual Performances** - Scatter plot
5. ✅ **Top 10 Bowlers** - Line chart
6. ✅ **Bowling Performances** - Combined scatter/line
7. ✅ **Top Cities** - Pie chart
8. ✅ **Dismissal Methods** - Count plot
9. ✅ **Top Fielders** - Bar chart
10. ✅ **Over-by-Over Analysis** - 4-subplot figure
11. ✅ **Toss Decisions** - Bar chart

All visualizations are **color-coded** with randomly generated palettes for clarity.

---

## 💡 Key Insights for Decision-Making

### For Teams
- Invest in quality wicket-keepers and death bowlers
- Consistency more valuable than occasional brilliance
- Home advantage exists but not decisive
- Balanced batting and bowling lineup crucial

### For Players
- Role specialization increases career longevity
- Death bowling skills command premium
- Fielding excellence differentiates teams
- Strike rate and consistency both important

### For League Management
- Venue distribution keeps competition interesting
- Multiple teams capable of winning
- Tournament format promotes aggressive batting
- Consistent quality matches maintain viewership

---

## 🔍 Statistical Summary

| Metric | Value |
|--------|-------|
| Total Deliveries | 260,920 |
| Total Matches | 700+ |
| Teams Analyzed | 8-10 |
| Seasons Covered | Multiple (till 2025) |
| Fielding Events | ~9,400 (with fielder) |
| Null Fielders | 251,566 (no fielding action) |

---

## 📝 Data Quality Notes

- ✅ All major data quality issues resolved
- ✅ Team names standardized
- ✅ Missing values handled appropriately
- ✅ Fielder data cleaned and verified
- ✅ No data points removed (only cleaned)

---

## 🎯 Potential Extensions

This analysis can be extended with:
- **Predictive Modeling**: Machine learning for match outcome prediction
- **Team Matchup Analysis**: Head-to-head historical records
- **Player Form Tracking**: Month-by-month performance trends
- **Impact Analysis**: Specific players' impact on match results
- **Injury Analysis**: How player absences affect team performance

---

## 📚 Libraries & Tools Used

| Tool | Purpose |
|------|---------|
| **Python 3** | Programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical visualizations |
| **Jupyter Notebook** | Interactive analysis environment |

---

## 📄 Report Format

A comprehensive **EDA Report** is included at the end of the notebook covering:
- Executive Summary
- Dataset Overview
- Data Cleaning Details
- Detailed Findings
- Key Insights & Implications
- Recommendations
- Conclusion

---

## 🤝 Contributing

To extend this analysis:
1. Ensure data format consistency
2. Add new analysis sections to appropriate notebooks
3. Update visualizations with consistent styling
4. Document all modifications in comments

---

## 📋 Checklist for Review

- ✅ Data files present and accessible
- ✅ Notebook runs without errors
- ✅ All visualizations display correctly
- ✅ Data cleaning applied and verified
- ✅ Report generated and comprehensive
- ✅ README documentation complete

---

## 📞 Contact & Support

For questions or issues:
- Review the comprehensive report in the notebook
- Check data cleaning section for methodology
- Verify all prerequisite libraries are installed

---

## 📅 Last Updated

**February 8, 2026**

---

## 🏁 Quick Start Command

```bash
# Navigate to project directory
cd "IPL data Analysis"

# Start Jupyter Notebook
jupyter notebook Eda_Analysis/eda.ipynb
```

Then execute cells sequentially to see the complete analysis with visualizations and insights.

---

**Happy Analyzing! 🎉**

*For a detailed understanding of all findings and insights, please refer to the comprehensive EDA Report section in the notebook.*
