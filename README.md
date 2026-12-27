# LiquidityLink

**Retail inventory forecasting and replenishment planning**

[Explore the live app](https://liquiditylink-app.onrender.com/) · [Visit the product website](https://liquiditylink-public.onrender.com/)

I built LiquidityLink to help retail teams decide what to reorder, where to move stock, and which products need attention first. A retailer might have enough units across the business while one location is about to run out. LiquidityLink helps a planner compare demand with stock by product and location before placing another order.

## From sales history to a replenishment decision

1. **Review inventory.** Import inventory and sales records and compare stock across locations.
2. **Check the forecast.** Inspect projected demand, compare forecast scenarios and look for signs of a shortage or excess stock.
3. **Choose an action.** Review replenishment and transfer recommendations, then export a report for the team.

![Preview of the inventory action queue and eight-week demand forecast using illustrative data](forecast.jpg)

## Product walkthrough

### Choose a workspace

The welcome screen lets owners, inventory planners and people exploring the demo choose a starting view. This preference changes what they see first, while account permissions remain separate.

![LiquidityLink welcome screen with three workspace options](workspace.jpg)

### Explore nearby businesses

The marketplace combines a searchable list with a map. Public business listings use OpenStreetMap data. The map does not reveal a retailer’s private stock levels. Sample transfers are shown separately.

![LiquidityLink marketplace in a preview workspace with public business listings and a map](marketplace.jpg)

## Technical architecture

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Interface | JavaScript, HTML, CSS | Interactive inventory views, charts and reports |
| Application | Node.js, Express | Authentication, application requests and retail integrations |
| Storage | PostgreSQL | Persistent account and application data |
| Mapping | Leaflet, OpenStreetMap | Location search and public business markers |
| Hosting | Render | Public website, application frontend and backend service |

The frontend presents planning views and sends requests to the Express backend. The backend handles authenticated operations and communicates with PostgreSQL and external services. On smaller screens, the forecast view emphasizes the main trend and lets users expand the weekly detail.

## About this repository

This public portfolio contains a product walkthrough and preview screenshots. The application source, private datasets and deployment configuration are maintained separately.
