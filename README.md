# Student Data Table

A clean, responsive HTML and CSS interface for presenting tabular student academic records inside a centered card layout.

## Overview

This project provides a standalone static web view (`index.html` or `table.html`) built with semantic HTML5 and embedded CSS3. It pairs a high-contrast dark background (`#130202`) with a crisp white container card (`#ffffff`), navy header row (`#1a4180`), alternating row shading, and hover highlighting for clear readability.

## Key Features

- **Card-Based Layout:** Centers the table within a responsive container (`max-width: 1000px`, `width: 90%`) with rounded corners (`10px`) and subtle elevation shadow.
- **Structured Data Presentation:** Displays student records across five columns: `ID`, `Name`, `Age`, `Course`, and `Marks`.
- **Visual Hierarchy and Readability:** Uses a bold navy header (`#1a4180`) with white text, subtle cell borders (`#ddd`), zebra striping (`#f9f9f9`), and row hover states (`#f1f1f1`).
- **Zero External Dependencies:** Runs entirely on standard HTML and CSS with no external frameworks or build steps required.

## Project Structure

```text
student-data-table/
├── index.html
└── README.md
