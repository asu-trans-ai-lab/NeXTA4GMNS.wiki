# Nexta: Shortest Path Analysis Guide

This guide demonstrates how to use **Nexta** to conduct shortest path analysis, systematically prepare input and output data, and verify network quality through visualization.

Recorded Video
https://www.dropbox.com/scl/fi/bvqwu9juhqhcc9n30ai5z/Nexta-Shortest-Path-Analysis-Guide.mp4?rlkey=8uvov9ukg3x6pjv2pj9t0ydfv&dl=0

---

## Table of Contents
- [1. Installation and Setup](#installation-and-setup)
- [2. Dataset Preparation](#dataset-preparation)
- [3. Loading Data in Nexta](#loading-data-in-nexta)
- [4. Configuring Layers](#configuring-layers)
- [5. Shortest Path Search](#shortest-path-search)
- [6. Exploring and Modifying Path Statistics](#exploring-and-modifying-path-statistics)
- [7. Verifying Network Quality through Visualization](#verifying-network-quality-through-visualization)
- [8. Additional Resources](#additional-resources)

---

### 1. Installation and Setup
1. Download the latest version of **Nexta** from the [Nexta release page](https://github.com/path/to/nexta/releases).
2. Save the downloaded package in a release directory, for example, `2024.11.11.10`.
3. Unzip the package and navigate to the release folder.

### 2. Dataset Preparation
Prepare a standard dataset, such as the **Chicago Sketch Dataset**. Ensure it contains the following files:

- **Node File (`node.csv`)**:
  - Columns: `node_id`, `zone_id`, and coordinates (`x`, `y`).
- **Link File (`link.csv`)**:
  - Columns: `from_node`, `to_node`, `length` (in meters), `free_speed` (in km/h), number of lanes, capacity, and a `connected` flag (indicating if it connects to a zone center).

Ensure both files adhere to this format for compatibility with Nexta.

### 3. Loading Data in Nexta
1. Open the Nexta executable (a Windows application).
2. In Nexta, go to `File > Open Network Data` or drag and drop the dataset folder.
3. Load `node.csv` and `link.csv` to verify:
   - Number of nodes loaded (e.g., `933` nodes).
   - Total links, confirming data integrity.

### 4. Configuring Layers
- Access the **Layer Settings** in Nexta.
- Select `node_id` and `zone_id` for easier visualization.
- Highlight zones by `zone_id` to distinguish zone boundaries.

### 5. Shortest Path Search
1. In the **Path Layer**, specify the origin and destination nodes.
2. Use the left panel’s search function to find the shortest path (e.g., from `node 1` to `node 200`).
3. Review the path details:
   - **Total Distance**: (e.g., `75,000` meters or approximately `46` miles).
   - **Free Flow Travel Time**: Calculated based on the summation of link travel times along the path.

### 6. Exploring and Modifying Path Statistics
1. Use the **Path List Toolbar** to access detailed path information.
2. View link-level statistics, including:
   - **Link ID**, `from_node`, `to_node`, length, free speed, number of lanes, and capacity.
3. Optionally modify link attributes (e.g., lanes, capacity, free speed) to analyze different network configurations.

### 7. Verifying Network Quality through Visualization
Visualizing the shortest path provides crucial insights into the network’s accuracy and quality. Ensuring network quality involves:

1. **Visual Cross-Validation**: Confirm the calculated shortest path aligns with expected real-world routes.
2. **Consistency Check**: Use tools like Google Maps to compare the origin-destination path and verify distances. This step highlights any discrepancies, indicating issues in network data quality (e.g., missing links, misconfigured speed limits).
3. **Detailed Inspection**: Zoom in on specific links and examine attributes like length, capacity, and free speed to ensure they match real-world standards.
4. **Modification and Testing**: Adjust link attributes or connectivity flags based on observed discrepancies and re-run the shortest path analysis to validate adjustments.

**Importance**: Verifying visualization accuracy ensures that the shortest path results are realistic and reliable. This process helps identify and resolve issues within the dataset, such as improper link configurations or network coding errors, ultimately enhancing the robustness of the model.

### 8. Additional Resources
- [Nexta Documentation](https://github.com/path/to/nexta/documentation)
- [Example Datasets](https://github.com/path/to/nexta/datasets)
- [Nexta Wiki Home](https://github.com/path/to/nexta/wiki)


