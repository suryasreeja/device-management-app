# Device Delivery Management System

## Overview
Device Delivery Management System is a custom ServiceNow application developed to automate the complete AI device request lifecycle. The application enables users to request devices through the Service Catalog, automates approvals, assigns dispatch tasks, and tracks deliveries using Flow Designer.

## Features
- Service Catalog for AI device requests
- Approval workflow using Flow Designer
- Dispatch task automation
- Role-based access control (ACLs, Roles, Groups)
- Catalog Client Scripts for validation and total amount calculation
- UI Policies for dynamic form behavior
- Scheduled Jobs for failed delivery reminders
- Event-based email notifications
- GitHub Source Control integration

## Technologies Used
- ServiceNow
- JavaScript
- Flow Designer
- Service Catalog
- ACL
- CMDB
- GlideRecord
- GitHub

## Workflow
1. User submits a device request.
2. Request is sent for Release Team approval.
3. On approval, a dispatch task is created.
4. Dispatch team processes the request.
5. Delivery status is updated automatically.
6. Scheduled Jobs trigger reminders for failed deliveries.
7. Event-based notifications keep users informed.

## Key Modules
- AI Devices
- Device Requests
- Service Catalog
- Flow Designer
- Scheduled Jobs
- Notifications

## Screenshots
Screenshots of the application are available in the **screenshots** folder.

## Outcome
Developed an end-to-end ServiceNow workflow that automated device request processing, improved operational efficiency, and implemented secure role-based access.
