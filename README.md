# AeroVerse: 3D Flight Network Explorer and Airport Shutdown Simulator

A Django and Next.js project that puts the world's airport network on a 3D globe. You can find a route between any two airports, close a big hub and see which parts of the map lose their connection, and ask an AI what just happened.

![AeroVerse 3D flight network explorer on a laptop](https://project-api.codeaj.com/media/projects/images/aeroverse-3d-flight-network-explorer-airport-shutdown-simulator.webp)

**Get the full source code:** [AeroVerse on CodeAj Marketplace](https://projects.codeaj.com/projects/aeroverse-3d-flight-network-explorer-airport-shutdown-simulator/)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## What is AeroVerse?

AeroVerse is an analysis and simulation tool for the global airline network. It loads 7,697 airports and 37,109 routes into a graph, works out which airports matter most, and lets you break the network on purpose to see how it copes.

It isn't a live flight tracker. The routes come from a fixed OpenFlights snapshot from around 2014, so the same shutdown gives the same answer every time. That makes it easy to demo and easy to explain.

## Features

- **3D globe:** airports are coloured by how connected they are, from small feeder airports up to global hubs. The busiest airport pairs show as arcs.
- **Airport details:** click a hub to see where it flies, how many routes it has, and its PageRank and betweenness scores.
- **Route finder:** get the shortest path between two airports, either by distance or by fewest stops. A small plane flies the route on the globe.
- **Shutdown simulator:** close one or more airports, or start from a preset such as Dubai, London Heathrow, Atlanta or Delhi. You see how many routes disappear, which airports get cut off and which countries are hit hardest, as a chart or a table.
- **Before and after trips:** add a journey like Bengaluru to London and compare it with and without the closed airports.
- **Route suggestions:** a machine learning model looks at airport pairs that are two stops apart and ranks the ones that look most like they should have a direct flight.
- **Airport groups:** a clustering model sorts the connected airports into groups based on their network features.
- **Ask AI (optional):** a chat tab powered by the Groq API. It can only use four of the app's own tools, so its answers come from the app's data, and the results are drawn on the globe. Everything else works without an API key.
- **Small touches:** plain and colourful themes, shareable links that open straight into a route or a shutdown, a mobile layout, and support for reduced-motion settings.

## How it works

```
Kaggle airports CSV + OpenFlights routes
        |
        v
Django import commands  -->  SQLite
        |
        v
NetworkX graph: PageRank, betweenness, Louvain communities
        |
        v
scikit-learn: KMeans clustering + link prediction
        |
        v
Django REST Framework API
        |
        v
Next.js + React frontend with a react-globe.gl / Three.js globe
```

The backend imports the raw data, builds a directed graph and stores the network metrics in the database. The ML models are trained locally with a single management command. For the route suggestions, a share of real routes is held back before training so the model is checked on routes it has never seen. The frontend only shows what the API returns, so the numbers on screen match the database.

![AeroVerse project overview](https://project-api.codeaj.com/media/projects/slider_images/aeroverse-3d-flight-network-explorer-airport-shutdown-simulator-slide-1.webp)

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3.10+, Django 5.2, Django REST Framework |
| Graph and data | NetworkX, SciPy, pandas |
| Machine learning | scikit-learn (KMeans, HistGradientBoosting) |
| AI chat | Groq API with tool calling (optional) |
| Database | SQLite |
| Frontend | Next.js 16, React 19, TypeScript |
| 3D and charts | Three.js, react-globe.gl, Recharts |
| Styling and state | Tailwind CSS 4, Zustand |
| Data | Kaggle World Airport Network, OpenFlights routes (Open Database License) |

## Who is it for?

- BTech CSE, MCA, BCA and BSc IT students who want a final year or major project that goes beyond a CRUD app
- Anyone learning graph algorithms such as Dijkstra, PageRank and connected components with a visual result
- Developers building a portfolio piece in data visualisation, network analysis or 3D on the web

You'll find it easier to follow if you know basic Python and JavaScript.

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[AeroVerse: 3D Flight Network Explorer and Airport Shutdown Simulator](https://projects.codeaj.com/projects/aeroverse-3d-flight-network-explorer-airport-shutdown-simulator/)**

The download has the Django backend, the Next.js frontend, the airport and route data files, the import, metrics and training commands, the Django tests, and a setup guide. If you'd like help installing it or understanding the code, a setup and code walkthrough is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, machine learning, Next.js and more.
