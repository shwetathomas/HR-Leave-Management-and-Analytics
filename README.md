# HR Leave Management & Analytics Solution

An end-to-end HR Leave Management solution built using Microsoft Power Platform.

This project demonstrates how employees can submit leave requests, how managers can review and approve or reject requests, and how HR teams can monitor leave activity through interactive Power BI dashboards.

## Technologies Used

- Microsoft SharePoint – Leave request data storage
- Power Apps – Canvas application for leave submission and tracking
- Power Automate – Automated leave approval workflow
- Power BI – HR leave analytics and reporting
- Power Query – Data transformation
- DAX – Measures and calculations

## Solution Features

### 1. SharePoint
- SharePoint list used to store leave request details.
- Tracks employee information, leave type, dates and request status.

### 2. Power Apps
- Dashboard displaying total, pending, approved and rejected requests.
- Leave request submission form.
- Automatic employee email population using the signed-in user's account.
- Leave history filtered for the signed-in employee.
- Form validation for required fields and date selection.

### 3. Power Automate
- Triggers when a new leave request is created.
- Sends an approval request.
- Updates the request status to Approved or Rejected based on the response.

### 4. Power BI
- HR Leave Analytics Dashboard.
- KPI cards for leave request statistics.
- Visual analysis by leave type and request status.
- Monthly leave request trend.
- Interactive Leave Type and Status slicers.
- Leave Request Details page with cross-page filtering.

The portfolio Power BI report uses a fictional sample dataset.

## Technical Implementation

### Power BI – DAX
Implemented measures for:
- Total, Pending, Approved and Rejected Leave Requests
- Total Leave Days and Average Leave Duration
- Approved and Pending Leave Days
- Approval Rate using DIVIDE()

### Power Query
- Cleaned and transformed leave request data.
- Assigned appropriate data types.
- Created a calculated LeaveDuration column using start and end dates, including both dates.

### Power Apps
- Used Power Fx formulas for form validation and data submission.
- Implemented automatic employee email population.
- Filtered leave history based on the signed-in employee.
- Built dashboard KPI cards and recent request views.

### Power Automate
- Configured an automated approval workflow.
- Used approval outcomes to update SharePoint request statuses.
- Tested both approval and rejection scenarios.

## Project Structure

- `01-SharePoint` – SharePoint screenshots
- `02-PowerApps` – Power Apps screenshots
- `03-PowerAutomate` – Power Automate workflow screenshots
- `04-PowerBI` – Power BI report and screenshots
- `05-Documentation` – Project documentation

## Note

This repository is a portfolio demonstration. The Power BI portfolio report uses synthetic data and does not contain the original company SharePoint connection or real employee records.
