# Last.fm Asia - Network Analysis Project
B107 Data Driven Strategic Decision Making

This is my submission for the Last.fm Asia social network analysis. 

### What is in this folder:
- analysis.ipynb: The Python code I used to calculate the network stats.
- lastfm_asia_edges.csv: The original data file from SNAP.
- results.png: The charts showing the network map and the degree distribution.

### Quick Results from my 1500 node sample:
- Average Path Length: 2.35
- Clustering Coefficient: 0.43

I used a BFS sampling method to make sure the graph stayed connected so I could get an accurate path length. The results show a "Small World" effect which is explained more in my 3000-word report.
