# Storytelling: Bicycle Event Stream Dashboard 🚴‍♀️📊

## 🎯 Objective
Analyze bicycle-related events to uncover usage patterns, behavioral trends, and opportunities for operational improvement.

## 📍 Context
The data was collected from [Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/transform-sample-data-and-route-to-kql#create-an-eventstream), using a sample dataset of available bicycles. It includes information such as BikePoint, Street, Neighbourhood, Latitude, Longitude, No_Bikes, and No_Empty_Docks.

## 🔍 Key Findings
- Neighborhoods like Belgravia, Chelsea, Fitzrovia, Old Ford, and Victoria show significant imbalances, while others maintain better dock-bike equilibrium.
- Areas such as Battersea and Mile End frequently experience dock congestion, whereas Chelsea, Belgravia, and Knightsbridge consistently struggle with bike shortages.

## 📊 Visualizations
Dashboard images are available in the `img/` folder.

## 📁 Queries
The queries used to generate charts and comparative analyses are located in the `queries/` folder.

## 💡 Conclusions
This dashboard doesn’t just reflect past events — it highlights areas that need attention. With these insights, decision-makers can anticipate shortages, reallocate resources, and enhance commuter experience through smart, data-driven strategies.

## 🛠️ Next Steps
- Connect the KQL Database to Power BI Desktop for enhanced visualization and reporting.
