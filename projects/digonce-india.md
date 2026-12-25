# DigOnce INDIA: coordinating roadworks across teams

[Back to portfolio](../README.md) · [Open the live preview](https://digonce-india.onrender.com)

## The problem

Planning authorities, utilities, and contractors each need different information before and during excavation. A project can stall if one team cannot see which stretch another team is working on or what still needs to be reviewed.

## The workflow

1. **Planning Authority** registers a proposed roadwork, attaches documents, and reviews its location on the map.
2. **Utility Department** reviews the coordination request and responds from its own workspace.
3. **Contractor** records field activity and progress on assigned work.
4. **Citizen** can view public roadwork information without access to internal coordination.

## The engineering decisions

- **Map alongside records:** The map shows where work is planned. The project record carries documents, responsibilities, and progress that do not belong on a marker.
- **Role-specific workflows:** People see the actions relevant to their roles. Public information is separate from internal coordination.
- **Documents as part of review:** Project PDFs accompany the application so planning and utility teams can refer back to the same source material.

**Stack:** React, Node.js, PostgreSQL, Leaflet. The linked deployment is a preview, not an official municipal service. Some workflows require approved role accounts.
