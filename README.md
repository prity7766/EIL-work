# EIL EMPLOYEE INTRANET PORTAL
## Software Requirements Specification, System Architecture & Development Standards

**Organization:** Engineers India Limited (EIL)  
**Project Name:** EIL Employee Intranet Portal  
**Application Type:** Employee Self-Service (ESS) Web Application  
**Document Type:** Consolidated Technical Project Specification  
**Document Version:** 2.0  
**Development Phase:** Frontend UI, ASP.NET Core MVC, Razor Views & Mock Data  
**Project Lead:** Vishal  
**Primary Design Reference:** Approved EIL Figma Design

---

# 1. DOCUMENT PURPOSE

## 1.1 Purpose of This Document

This document establishes the functional requirements, technical architecture, development standards, UI/UX guidelines and implementation methodology for the EIL Employee Intranet Portal.

It serves as a common technical reference for all developers and team members involved in the project.

The document aims to:

- Define the application objectives and development scope.
- Establish consistent technical and architectural standards.
- Describe the responsibilities of all 14 application modules.
- Define the common UI/UX design system.
- Establish the MVC architecture and service-layer structure.
- Define mock-data implementation requirements.
- Ensure future compatibility with Oracle Database.
- Standardize development, testing and Git collaboration.
- Prevent inconsistent implementations across different modules.

All team members must follow this document while developing or modifying application screens.

# 2. PROJECT INTRODUCTION

## 2.1 Project Overview

The EIL Employee Intranet Portal is an internal web-based Employee Self-Service (ESS) application designed for Engineers India Limited.

The portal aims to provide employees with a centralized digital platform to access their employment-related information, attendance details, leave balances, allowances, claims, service records, performance information, training opportunities and organizational announcements.

Instead of requiring employees to navigate through multiple independent systems to understand their employment-related information, the portal will provide a unified dashboard with clear information and relevant status updates.

The application will be developed using ASP.NET Core MVC, C#, Razor Views, HTML, CSS, JavaScript and Bootstrap 5.

During the current development phase, all information will be provided through mock services and dummy data.

## 2.2 Project Vision

To develop a professional, accessible, information-centric and maintainable employee intranet application that provides a consistent employee experience while supporting future integration with EIL's enterprise systems.

## 2.3 Project Objectives

The main objectives are:

1. Develop a centralized employee self-service dashboard.
2. Provide convenient access to employee profile information.
3. Display attendance and leave-related information.
4. Provide visibility into allowances and employee benefits.
5. Display claims and reimbursement information.
6. Provide access to employee service records.
7. Display performance and appraisal information.
8. Provide training and development information.
9. Display employee awards and achievements.
10. Provide innovation and suggestion-related information.
11. Display employee requests and their current statuses.
12. Provide access to employee welfare information.
13. Display important notices and organizational circulars.
14. Highlight notifications, pending actions and reminders.
15. Provide relevant help and support information.
16. Establish a modular architecture that supports future Oracle Database integration.

# 3. PROJECT SCOPE

## 3.1 Scope of the Current Development Phase

The current development phase focuses on:

**Frontend UI + Razor Views + Mock/Dummy Data**

The development team is responsible for implementing the user interface, application navigation, Razor Views, reusable components, Models, ViewModels and mock services.

### Included in Current Scope

- ASP.NET Core MVC project structure.
- C# application development.
- Razor View implementation.
- HTML5 and CSS3.
- Bootstrap 5 integration.
- JavaScript-based UI interactions.
- Common application layout.
- Shared header and sidebar.
- Reusable Razor partial views.
- All 14 application screens.
- Models and ViewModels.
- Service interfaces.
- Mock service implementations.
- Dummy data.
- Responsive UI.
- Functional screen testing.
- Git and GitHub collaboration.

## 3.2 Out of Scope

The following activities are excluded from the current phase:

- Oracle Database integration.
- Production authentication.
- Production authorization.
- Real employee data integration.
- Production deployment.
- Final enterprise-system integrations.

These activities will be considered in future phases when the required technical documentation, access permissions, database schema and organizational approvals become available.

## 3.3 Information-First Application Principle

The application must primarily function as an information and employee-dashboard interface.

Employees should be able to understand their information and current status directly within the portal.

For example, an employee should be able to view:

- Available allowance.
- Amount already claimed.
- Remaining entitlement.
- Current status.
- Applicable claim cycle.

The portal should not unnecessarily redirect employees to external websites merely to display information.

Where actual submission requires another official system, the portal should communicate the relevant instructions, status and requirements clearly.

# 4. TECHNOLOGY STACK

## 4.1 Required Technology Stack

| Component | Technology |
|---|---|
| Application Framework | ASP.NET Core MVC |
| Programming Language | C# |
| Frontend View Engine | Razor |
| View File Format | .cshtml |
| Markup Language | HTML5 |
| Styling | CSS3 |
| Client-side Scripting | JavaScript |
| UI Framework | Bootstrap 5 |
| Application Architecture | MVC |
| Data Presentation | Models and ViewModels |
| Service Architecture | Interface-based Services |
| Current Data Source | Mock/Dummy Data |
| Future Database | Oracle Database |
| Version Control | Git |
| Repository Hosting | GitHub |
| Development IDE | Visual Studio 2022 |

## 4.2 Technology Responsibilities

**ASP.NET Core MVC:** Provides the main application framework and request-handling architecture.

**C#:** Implements controllers, models, service interfaces and service implementations.

**Razor Views:** Renders dynamic employee information and application screens.

**HTML5:** Defines the structure of application pages.

**CSS3:** Provides styling and maintains the approved EIL visual identity.

**Bootstrap 5:** Supports responsive layouts and reusable UI patterns.

**JavaScript:** Handles client-side interactions and interface behavior.

**Mock Services:** Provide sample information during the current development phase.

**Oracle Database:** Intended for future enterprise data integration.

# 5. SYSTEM ARCHITECTURE

## 5.1 Architecture Overview

The application must follow a clean ASP.NET Core MVC architecture with a separate service layer.

The architecture should maintain separation between:

- Presentation layer.
- Application request-handling layer.
- Business and service layer.
- Data source layer.

## 5.2 Current System Architecture

```text
             EMPLOYEE
                |
                v
          WEB BROWSER
                |
                v
         RAZOR VIEW (.cshtml)
                |
                v
            CONTROLLER
                |
                v
         SERVICE INTERFACE
                |
                v
           MOCK SERVICE
                |
                v
            DUMMY DATA
```

## 5.3 Future System Architecture

```text
             EMPLOYEE
                |
                v
          WEB BROWSER
                |
                v
         RAZOR VIEW (.cshtml)
                |
                v
            CONTROLLER
                |
                v
         SERVICE INTERFACE
                |
                v
          ORACLE SERVICE
                |
                v
         ORACLE DATABASE
```

## 5.4 Layer Responsibilities

### A. Presentation Layer

Responsible for displaying information to employees.

Components:

- Razor Views.
- Shared Layout.
- Partial Views.
- HTML.
- CSS.
- Bootstrap.
- JavaScript.

### B. Controller Layer

Responsible for:

- Handling HTTP requests.
- Calling appropriate service interfaces.
- Preparing ViewModels.
- Returning Razor Views.
- Managing application-level navigation.

Controllers must not directly implement database access logic.

### C. Service Layer

Responsible for:

- Retrieving application information.
- Providing data to controllers.
- Maintaining separation between controllers and data sources.
- Supporting future replacement of mock implementations.

### D. Data Layer

During the current phase, the data layer will provide mock/dummy information.

In the future, Oracle-backed services can replace the mock implementations.

## 5.5 Architecture Rules

1. Maintain MVC separation.
2. Keep controllers lightweight.
3. Use service interfaces.
4. Avoid direct database access from controllers.
5. Avoid business logic inside Razor Views.
6. Use Models and ViewModels appropriately.
7. Keep UI independent of the data source.
8. Maintain reusable application components.
9. Avoid unnecessary architectural complexity.

# 6. PROJECT DIRECTORY STRUCTURE

The project should follow this structure:

```text
EIL.EmployeePortal/
│
├── Controllers/
│   ├── HomeController.cs
│   ├── ProfileController.cs
│   ├── AttendanceController.cs
│   ├── AllowancesController.cs
│   ├── ClaimsController.cs
│   ├── ServiceRecordController.cs
│   ├── PerformanceController.cs
│   ├── TrainingController.cs
│   ├── AwardsController.cs
│   ├── InnovationController.cs
│   ├── RequestsController.cs
│   ├── WelfareController.cs
│   ├── NoticesController.cs
│   └── HelpController.cs
│
├── Models/
│
├── ViewModels/
│
├── Services/
│   ├── Interfaces/
│   └── Mock/
│
├── Data/
│   └── MockData/
│
├── Views/
│   ├── Shared/
│   │   ├── _Layout.cshtml
│   │   ├── _Header.cshtml
│   │   ├── _Sidebar.cshtml
│   │   ├── _Footer.cshtml
│   │   └── _NotificationPanel.cshtml
│   │
│   ├── Home/
│   ├── Profile/
│   ├── Attendance/
│   ├── Allowances/
│   ├── Claims/
│   ├── ServiceRecord/
│   ├── Performance/
│   ├── Training/
│   ├── Awards/
│   ├── Innovation/
│   ├── Requests/
│   ├── Welfare/
│   ├── Notices/
│   └── Help/
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── fonts/
│
├── Program.cs
├── appsettings.json
└── EIL.EmployeePortal.csproj
```

## 6.1 Folder Responsibilities

| Folder | Description |
|---|---|
| Controllers | Handles application requests |
| Models | Defines data structures |
| ViewModels | Contains data required by individual screens |
| Services/Interfaces | Defines service contracts |
| Services/Mock | Contains mock service implementations |
| Data/MockData | Contains sample development data |
| Views | Contains Razor application pages |
| Views/Shared | Contains reusable UI components |
| wwwroot/css | Contains CSS files |
| wwwroot/js | Contains JavaScript files |
| wwwroot/images | Contains images and icons |
| wwwroot/fonts | Contains font resources |

# 7. FUNCTIONAL REQUIREMENTS

The application must contain 14 primary modules.

## 7.1 Module 1 — Home Dashboard

**Objective:** Provide employees with a centralized overview of their employment information and activities.

### Information Requirements

- Employee information.
- Today's attendance.
- Shift timing.
- Leave balance.
- Allowance information.
- Claim information.
- Pending requests.
- Notifications.
- Notices and circulars.
- Important reminders.

### Expected Outcome

Employees should be able to understand their current status and important activities immediately after opening the dashboard.

## 7.2 Module 2 — My Profile

**Objective:** Display personal and employment-related information.

The module should provide access to relevant employee profile information and employment details.

## 7.3 Module 3 — Attendance & Leave

**Objective:** Provide information about attendance and leave.

Expected information includes:

- Attendance records.
- Attendance summary.
- Today's attendance status.
- Shift information.
- Leave balance.
- Leave-related information.

## 7.4 Module 4 — Allowances & Benefits

**Objective:** Display employee allowances, benefits and entitlement information.

Expected information:

- Allowance name.
- Annual eligibility.
- Claimed amount.
- Remaining amount.
- Current status.
- Claim cycle.

### Example

| Field | Value |
|---|---|
| Allowance | Magazine & Newspaper |
| Annual Eligibility | ₹8,000 |
| Claimed Amount | ₹5,000 |
| Remaining Amount | ₹3,000 |
| Status | Active |
| Claim Cycle | April 2026 – March 2027 |

## 7.5 Module 5 — Claims & Reimbursements

**Objective:** Provide visibility into employee claims and reimbursement records.

The screen should display relevant claim information, amounts and processing statuses.

## 7.6 Module 6 — Service Record

**Objective:** Provide access to employee service-related information and records.

## 7.7 Module 7 — Performance & Appraisal

**Objective:** Display employee performance and appraisal-related information.

## 7.8 Module 8 — Training & Development

**Objective:** Provide visibility into training opportunities and employee development information.

## 7.9 Module 9 — Awards & Recognition

**Objective:** Display awards, achievements and employee recognition information.

## 7.10 Module 10 — Innovation & Suggestions

**Objective:** Provide information about innovation opportunities and employee suggestions.

## 7.11 Module 11 — My Requests

**Objective:** Display employee requests and their current statuses.

## 7.12 Module 12 — Employee Welfare

**Objective:** Provide information about employee welfare, benefits and related announcements.

## 7.13 Module 13 — Notices & Circulars

**Objective:** Display organizational notices and circulars.

Expected information categories:

- HR announcements.
- Technical/R&D updates.
- Welfare announcements.
- Organizational notices.
- Important events.
- Relevant circular information.

## 7.14 Module 14 — Help & Support

**Objective:** Provide information and guidance to employees regarding portal usage and available support.

# 8. HOME DASHBOARD — DETAILED SPECIFICATION

## 8.1 Dashboard Objective

The Home Dashboard is the primary landing screen and the most important application module.

It should provide a consolidated overview of the employee's information, activities, entitlements, notifications and important organizational updates.

## 8.2 Dashboard Information Categories

### A. Employee Overview

Display relevant employee and employment information.

### B. Attendance and Leave Summary

Display:

- Today's attendance.
- Shift timing.
- Attendance summary.
- Available leave balance.

### C. Claims and Allowances

Display:

- Available allowance information.
- Claimed amounts.
- Remaining entitlement.
- Claim statuses.

### D. Pending Activities

Highlight:

- Pending submissions.
- Expiring items.
- Mandatory actions.
- Verification requirements.
- Important reminders.

### E. Organizational Updates

Display:

- Notices.
- Circulars.
- HR announcements.
- Technical/R&D updates.
- Welfare announcements.
- Important events.

### F. Employee Development and Welfare

Display relevant information about:

- Training.
- Awards.
- Recognition.
- Innovation opportunities.
- Welfare.
- Important policy information.

## 8.3 Dashboard Design Principles

1. Prioritize important employee information.
2. Maintain clear visual hierarchy.
3. Avoid unnecessary information overload.
4. Use consistent information cards.
5. Highlight pending actions clearly.
6. Use understandable status indicators.
7. Support vertical scrolling.
8. Allow future sections to be added without redesigning the entire dashboard.

# 9. UI/UX DESIGN SYSTEM

## 9.1 Primary Figma Reference

All developers must use the approved Figma design as the primary UI/UX reference.

**Figma:**  
https://www.figma.com/design/EoDexre0bKyougPz10RDXQ/Untitled?node-id=0-1&t=JiO8gDeYUwN5rBlm-1

Before creating or modifying any screen, developers must review the corresponding design.

## 9.2 Design Implementation Rules

- Follow existing typography.
- Follow approved color schemes.
- Maintain existing spacing.
- Follow card and button styles.
- Maintain consistent navigation.
- Use existing visual patterns.
- Avoid independent redesigns.
- Obtain project-lead approval for major design changes.

## 9.3 Accessibility Requirements

The portal must be usable by employees with different technical backgrounds and age groups.

Requirements:

- Clear labels.
- Readable text.
- Sufficient color contrast.
- Understandable buttons.
- Consistent icons.
- Clear status indicators.
- Comfortable spacing.
- Simple navigation.
- Minimal unnecessary animations.

## 9.4 Enterprise Design Language

The interface must follow a professional Government/PSU enterprise design language.

### Avoid

- Neon colors.
- Cyberpunk design.
- Excessive gradients.
- Excessive glassmorphism.
- Gaming-style components.
- Excessive animations.
- Excessively rounded cards.
- Unnecessary decorative elements.

### Prefer

- Clean layouts.
- Professional typography.
- Subtle borders.
- Moderate corner radius.
- Clear information hierarchy.
- Consistent spacing.
- Professional colors.
- Strong readability.
- Trustworthy enterprise appearance.

## 9.5 Cross-Module Consistency

All 14 screens must share:

- Header.
- Sidebar.
- Footer.
- Typography.
- Color palette.
- Buttons.
- Cards.
- Status badges.
- Icons.
- Spacing.
- Border radius.
- Shadows.
- Table styles.

# 10. COMMON LAYOUT AND REUSABLE COMPONENTS

## 10.1 Shared Razor Layout

The application must use a common `_Layout.cshtml` file.

The layout will contain the common application structure and render individual module content.

## 10.2 Shared Components

| Component | Purpose |
|---|---|
| _Header.cshtml | Application header |
| _Sidebar.cshtml | Navigation menu |
| _Footer.cshtml | Application footer |
| _NotificationPanel.cshtml | Notification interface |

## 10.3 Reusable UI Elements

The following elements should be implemented as reusable components or partial views:

- Employee Card.
- Allowance Card.
- Claim Card.
- Notice Card.
- Notification Item.
- Request Card.
- Status Badge.
- Progress Bar.
- Timeline Item.
- Empty State.
- Information Card.
- Section Header.

## 10.4 Reusability Guidelines

1. Avoid duplicated HTML.
2. Use shared Razor partials.
3. Maintain consistent styling.
4. Use meaningful names.
5. Keep components modular.
6. Ensure common components can be reused across multiple screens.

# 11. DATA MANAGEMENT AND SERVICE IMPLEMENTATION

## 11.1 Data Management Principle

All dynamic information displayed inside Razor Views must come through Models or ViewModels.

Business data should not be hardcoded directly into views.

### Incorrect Approach

```cshtml
<h2>Vishal</h2>
<p>12 Days Leave</p>
```

### Correct Approach

```cshtml
@model HomeDashboardViewModel

<h2>@Model.Employee.EmployeeName</h2>
```

## 11.2 Service Interface Requirement

Controllers must depend on service interfaces rather than directly depending on mock implementations.

### Interface Example

```csharp
public interface IEmployeeService
{
    Employee GetEmployee();
}
```

### Mock Implementation Example

```csharp
public class MockEmployeeService : IEmployeeService
{
    public Employee GetEmployee()
    {
        return new Employee
        {
            EmployeeName = "Vishal",
            EmployeeId = "EIL-14289",
            Designation = "Software Engineer (Intern)",
            Department = "ITS Infrastructure Management"
        };
    }
}
```

The above information is illustrative mock data from the original project documentation.

## 11.3 Future Service Replacement

Current:

```text
IEmployeeService
       |
       v
MockEmployeeService
```

Future:

```text
IEmployeeService
       |
       v
OracleEmployeeService
```

The UI should not need major modifications when the underlying data source changes.

## 11.4 Data Source Independence

The presentation layer must not depend on whether information originates from:

- Mock data.
- JSON.
- Oracle Database.
- API.

Controllers should receive information through service interfaces and prepare the appropriate ViewModels.

# 12. VIEWMODEL DESIGN

## 12.1 ViewModel Requirements

Pages that combine information from multiple application modules should use dedicated ViewModels.

## 12.2 Home Dashboard ViewModel

```csharp
public class HomeDashboardViewModel
{
    public Employee Employee { get; set; }

    public AttendanceSummary Attendance { get; set; }

    public LeaveBalance Leave { get; set; }

    public List<Allowance> Allowances { get; set; }

    public List<Claim> Claims { get; set; }

    public List<EmployeeRequest> Requests { get; set; }

    public List<Notification> Notifications { get; set; }

    public List<Notice> Notices { get; set; }
}
```

## 12.3 Razor View Integration

```cshtml
@model HomeDashboardViewModel
```

## 12.4 ViewModel Guidelines

- Create dedicated ViewModels for complex screens.
- Use meaningful property names.
- Include only required presentation information.
- Keep business logic outside the View.
- Avoid direct database dependencies.
- Maintain future integration compatibility.

# 13. RESPONSIVE DESIGN REQUIREMENTS

The application must support:

- Desktop.
- Laptop.
- Tablet.
- Smaller screens where applicable.

## 13.1 Implementation Guidelines

1. Use Bootstrap 5 responsive utilities.
2. Maintain proper content spacing.
3. Prevent unnecessary horizontal overflow.
4. Keep text readable.
5. Ensure cards adapt to available space.
6. Make tables usable on smaller screens.
7. Ensure navigation remains accessible.
8. Support vertical scrolling.
9. Prevent new dashboard sections from breaking the layout.

# 14. NAVIGATION STRUCTURE

The following primary navigation must remain consistent across the application.

1. Home.
2. My Profile.
3. Attendance & Leave.
4. Allowances & Benefits.
5. Claims & Reimbursements.
6. Service Record.
7. Performance & Appraisal.
8. Training & Development.
9. Awards & Recognition.
10. Innovation & Suggestions.
11. My Requests.
12. Employee Welfare.
13. Notices & Circulars.
14. Help & Support.

Navigation should be implemented using the shared sidebar.

Active menu items must be visually distinguishable.

Internal application navigation should work consistently across all modules.

# 15. NON-FUNCTIONAL REQUIREMENTS

The following requirements define the expected quality of the application.

## 15.1 Usability

The interface must be simple and understandable for employees with different levels of technical familiarity.

## 15.2 Maintainability

The application must use modular code, reusable components and consistent naming conventions.

## 15.3 Scalability

The architecture should allow additional modules and functionality to be introduced without restructuring the entire application.

## 15.4 Responsiveness

The application must adapt to supported screen sizes.

## 15.5 Readability

Text, tables, financial values and status indicators must remain clearly readable.

## 15.6 Consistency

All application modules must follow the same design system and shared layout.

## 15.7 Data Source Independence

The presentation layer must remain independent of the underlying data source.

## 15.8 Accessibility

The application must provide clear labels, sufficient contrast and straightforward navigation.

# 16. CODING STANDARDS

All developers must follow these rules.

### Rule 1 — Follow the Approved Figma Design

Do not independently redesign screens without project-lead approval.

### Rule 2 — Avoid Hardcoded Business Data

Use Models and ViewModels.

### Rule 3 — Do Not Integrate Oracle Now

Use mock data during the current development phase.

### Rule 4 — Keep Database Logic Outside Controllers

Use service interfaces and appropriate implementations.

### Rule 5 — Avoid Duplicate UI

Use shared layouts and partial views.

### Rule 6 — Maintain Meaningful Naming

Recommended:

- AllowanceService.
- ClaimService.
- EmployeeRequest.
- HomeDashboardViewModel.

Avoid:

- TestService.
- Data2.
- TempController.
- NewPage.
- FinalPage2.

### Rule 7 — Separate Presentation and Business Logic

Razor Views must primarily handle presentation.

### Rule 8 — Test Every Screen

Test normal data, empty data, long text, multiple records, no pending items, large numbers and different screen sizes.

# 17. TESTING AND QUALITY ASSURANCE

## 17.1 Testing Objectives

Testing must ensure that every module follows the approved design, works correctly and remains compatible with the common application layout.

## 17.2 Required Test Scenarios

| Test Case | Expected Result |
|---|---|
| Normal data | Information displays correctly |
| Empty data | Appropriate empty state appears |
| Long text | Layout remains readable |
| Multiple records | Records display correctly |
| No pending items | Appropriate no-pending status appears |
| Large numbers | Values remain readable |
| Desktop | Layout works correctly |
| Laptop | Layout works correctly |
| Tablet | Layout remains responsive |
| Navigation | Internal navigation works |
| Browser console | No unnecessary errors |
| Broken links | No broken links |

## 17.3 UI Testing

Every screen must be compared against the corresponding Figma design.

The following must be checked:

- Alignment.
- Spacing.
- Typography.
- Colors.
- Card dimensions.
- Buttons.
- Icons.
- Navigation.
- Responsive behavior.

## 17.4 Integration Testing

Verify that:

- Controllers call the correct services.
- ViewModels receive the required information.
- Razor Views render the supplied data.
- Shared layouts work across modules.
- Navigation does not break existing screens.

# 18. GIT AND GITHUB COLLABORATION

## 18.1 Repository Synchronization

Before starting development:

```bash
git pull
```

## 18.2 Feature Branch Creation

Each developer must create a separate feature branch for the assigned module.

Example:

```bash
git checkout -b feature/attendance-ui
```

Other examples:

```bash
git checkout -b feature/claims-ui

git checkout -b feature/awards-ui

git checkout -b feature/notices-ui
```

## 18.3 Commit Message Standards

Recommended:

```text
feat: add attendance dashboard UI

feat: add claims information cards

fix: correct responsive sidebar

style: align notice card with Figma
```

Avoid unclear messages such as:

```text
update
changes
final
final2
new
```

## 18.4 Pull Request Checklist

Before raising a Pull Request, verify:

- [ ] Approved Figma design followed.
- [ ] Shared layout implemented.
- [ ] No duplicated global UI.
- [ ] No hardcoded employee information in Razor.
- [ ] Appropriate ViewModel used.
- [ ] Dummy data supplied through a service.
- [ ] Responsive layout verified.
- [ ] No unnecessary browser console errors.
- [ ] No broken links.
- [ ] No unnecessary external redirects.
- [ ] Naming conventions followed.
- [ ] Code formatted.
- [ ] Existing screens remain functional.

# 19. DEVELOPMENT PHASES

The project should be developed in an organized sequence.

| Phase | Development Activity |
|---|---|
| Phase 1 | ASP.NET Core MVC project setup |
| Phase 2 | Folder structure and MVC architecture |
| Phase 3 | Shared layout and common components |
| Phase 4 | Home Dashboard development |
| Phase 5 | Development of remaining 13 modules |
| Phase 6 | Mock services and ViewModel integration |
| Phase 7 | Responsive UI implementation |
| Phase 8 | Functional and integration testing |
| Phase 9 | GitHub integration and code review |

The above phases define a recommended implementation sequence, not additional production functionality.

# 20. PROJECT GOVERNANCE AND RESPONSIBILITIES

**Project Lead: Vishal**

The project lead is responsible for coordinating major UI/UX, architecture and cross-module decisions.

The following changes must be discussed with the project lead before implementation:

- Major architecture changes.
- Global UI/UX modifications.
- Shared layout modifications.
- Navigation changes.
- Common component modifications.
- Cross-module functionality changes.

Developers must coordinate their work to maintain consistency across the application.

# 21. DEFINITION OF DONE

A screen will be considered complete when the following conditions are satisfied:

1. The UI matches the approved Figma design.
2. The common EIL layout is used.
3. Responsive behavior works correctly.
4. Razor Views are implemented properly.
5. Data is passed through the appropriate Model/ViewModel.
6. Dummy data is provided through a service.
7. No database dependency is introduced.
8. No unnecessary external redirection exists.
9. Empty, loading and error states have been considered.
10. Code is clean and understandable for the next developer.

All applicable criteria must be checked before a module is marked complete.

# 22. FUTURE INTEGRATION STRATEGY

The current application architecture must support future enterprise integration.

Once the required access and technical specifications become available, the project may proceed with:

- Oracle Database integration.
- Real employee data retrieval.
- Production authentication.
- Production authorization.
- Integration with official enterprise systems.
- Production deployment.

The current implementation must not introduce dependencies on these future capabilities.

The transition from mock services to Oracle-backed services should preserve existing service contracts and presentation models wherever possible.

# 23. FINAL PROJECT DEVELOPMENT PRINCIPLES

All team members must follow these principles:

1. Follow the approved Figma design.
2. Maintain a clean ASP.NET Core MVC architecture.
3. Use shared Razor layouts and reusable components.
4. Keep business logic separate from presentation.
5. Use Models and ViewModels for dynamic information.
6. Use mock services during the current phase.
7. Avoid Oracle integration until officially authorized.
8. Maintain consistent navigation and UI design.
9. Ensure responsive behavior.
10. Test all modules before integration.
11. Follow Git and GitHub collaboration standards.
12. Keep the application maintainable and ready for future expansion.
13. Provide employee information directly inside the portal wherever applicable.
14. Discuss major architectural and cross-module changes with the project lead.

---

# 24. OFFICIAL PROJECT REFERENCE

**Project:** EIL Employee Intranet Portal  
**Organization:** Engineers India Limited  
**Document:** Consolidated Software Requirements Specification and Technical Development Standards  
**Version:** 2.0  
**Project Lead:** Vishal  

**Primary UI/UX Reference:**  
https://www.figma.com/design/EoDexre0bKyougPz10RDXQ/Untitled?node-id=0-1&t=JiO8gDeYUwN5rBlm-1

**Current Development Scope:**  
ASP.NET Core MVC + C# + Razor Views + HTML5 + CSS3 + JavaScript + Bootstrap 5 + Mock/Dummy Data.

**Future Database:** Oracle Database.

---

**END OF DOCUMENT**

This document serves as the consolidated technical and development reference for the EIL Employee Intranet Portal. All development activities must follow the defined requirements, architectural principles, design standards and project scope.
