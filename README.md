# Gas-vs-EVs
Hypothesis: the increase in gasoline prices in the United States has contributed to a turning point in American consumer preferences toward electric vehicle adoption.

Conclusion: My hypothesis was not fully supported because EV market share continued increasing even after gasoline prices began decreasing.

##  Graph 4 Overview 
Using Claude, I created a 3D bar graph using Seaborn and Pandas, where bar height represents EV market share and darker shades of red represent higher gasoline prices.

The graph partially supported my hypothesis because gasoline prices and EV adoption increased significantly between 2020 and 2022. However, EV adoption continued increasing despite falling gasoline prices, suggesting that other factors influenced consumer preferences.

## Challenges I Ran Into
The biggest challenge I encountered was implementing the logic behind my dynamic graph. I had to figure out how to take the user's start and end year inputs, loop through the dataset, and filter the year, gasoline price and market share values so that they were aligned and corresponding with each other. I had to figure out how to use twinx() in Matplotlib, work with separate objects that shared the same x-axis, and customize their labels, scales and colors. This helped me understand how to manipulate datasets and generate customized charts based on input.

## What I'd Improve With More Time
With more time, I would improve my dynamic graphs by allowing users to select different variables (like specific types of EVs) rather than just the year range. I would also expand my dataset to include EV prices, charging station availability, and government decisions to better understand what is influencing EV adoption.

Made by Ryan Gupta — https://github.com/ryfcx2
