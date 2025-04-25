# RoboTrace

<table>
  <tr>
    <td>
      <img src="/robotrace\.wiki/static/images/robotrace.png" alt="RoboTraceLogo" width="200"/>
    </td>
    <td>
      RoboTrace is a graphical interface to handle robotic system data and analyze them with process mining techniques. This repository contains the tool for performing the process mining-based analysis to discover robots behavior via a DFG enhanced with contextual perspectives.
    </td>
  </tr>
</table>



## Example Scenario Overview

Explore how our system supports comprehensive analysis of multi-robot behavior, from raw event logs to detailed process insights.

---

### 🗂️ Step 1: Uploading Event Logs  
Easily upload your event logs for analysis.

![Uploading](/robotrace\.wiki/static/imgs/log_upload.png)

---

### 🔍 Step 2: Filtering Events  
Use the intuitive sidebar to filter logs by resource name and/or case identifier for more focused analysis.

![Filtering](/robotrace\.wiki/static/imgs/filtering.png)

---

## 🔄 Discovering the Directly-Follows Graph (DFG)

Visualize the behavior of the mission using a DFG. You can highlight incoming and outgoing edges to better understand process flows.

![DFG](/robotrace\.wiki/static/imgs/dfg.png)  
*Frequency DFG*

![DFG Performance](/robotrace\.wiki/static/imgs/dfg-p.png)
*Performance DFG*

---

## 💡 Process Enhancement Perspectives

Enhance your analysis with visual analytics of three contextual perspectives:  
- **Spatial** – View robots spatial occupancy  
- **Energy** – View energy consuption of the activities 
- **Communication** – Analyze robots interaction in terms of received and lost messages

![Enhancement](/robotrace.wiki/static/imgs/enhancement.png)
*Enhancement Visualizations*

![Enhancement Detailed](/robotrace\.wiki/static/imgs/enhancement-1.png)
*Enhancement Interface*
