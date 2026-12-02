Student Data Table Component

Overview

The Student Data Table Component is a lightweight, self-contained HTML5 and CSS3 interface designed for displaying structured academic records. Engineered with clean semantic markup and modern CSS styling, this template provides an accessible, high-contrast card layout suitable for administrative dashboards, student portals, and reporting prototypes without requiring external libraries or build tools.

Key Capabilities

Responsive Card Architecture: Encapsulates tabular data within a centered, fluid .container (max-width: 1000px) featuring subtle elevation (box-shadow) and rounded geometry (border-radius: 10px).

Visual Hierarchy & Scannability: Utilizes a high-contrast header (#1a4180), alternating row striping (#f9f9f9), and interactive row hover states (#f1f1f1) to minimize visual fatigue when scanning dense datasets.

Zero-Dependency Footprint: Implemented using pure standard-compliant HTML5 and embedded CSS3, ensuring immediate portability across environments.

Data Schema

The table structures student records using the following fields:

ID (Integer): Unique primary identifier for the student record (e.g., 1).

Name (String): Student's given name (e.g., Reema).

Age (Integer): Student's chronological age in years (e.g., 20).

Course (String): Enrolled academic program or degree track (e.g., B.Tech).

Marks (Integer): Cumulative evaluation score (e.g., 91).

Project Structure

student-data-table/
├── index.html          # Core HTML structure and embedded CSS stylesheet
└── README.md           # Project documentation


Installation & Usage

Clone or Download: Save the source markup locally as index.html.

Launch: Open index.html in any modern standards-compliant web browser (e.g., Google Chrome, Mozilla Firefox, Microsoft Edge, Apple Safari).

Integrate: To embed this component into an existing web application, extract the .container markup and migrate the embedded <style> rules into your primary stylesheet.

Configuration & Customization

Visual properties can be adjusted directly within the <style> block of index.html:

body (background-color: #130202): Controls the outer viewport backdrop color.

.container (max-width: 1000px): Sets the maximum horizontal boundary of the card.

th (background-color: #1a4180): Defines the table header fill color.

tr:nth-child(even) (background-color: #f9f9f9): Configures alternating row striping.

tr:hover (background-color: #f1f1f1): Specifies the active cursor hover highlight.

Appending Records

To insert additional student entries, append a new <tr> element within the <tbody> section following the established cell order:

<tr>
    <td>6</td>
    <td>Aarav</td>
    <td>23</td>
    <td>M.Sc</td>
    <td>94</td>
</tr>


Browser Compatibility

Tested and verified across current stable releases of:

Google Chrome

Mozilla Firefox

Microsoft Edge

Apple Safari
