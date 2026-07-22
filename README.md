\# Dockerized IT Ticketing System



A self-hosted IT help-desk lab built with Docker Compose, GLPI, and MySQL.



\## Project Overview



This project simulates a small company help-desk environment. GLPI runs as the ticketing application while MySQL stores users, tickets, comments, and configuration data.



The environment includes:



\- A containerized GLPI help-desk application

\- A separate MySQL database container

\- Persistent Docker volumes

\- Technician and employee user accounts

\- A complete ticket lifecycle from submission to resolution



\## Technologies Used



\- Docker Desktop

\- Docker Compose

\- GLPI

\- MySQL 8.4

\- Windows PowerShell

\- WSL 2



\## Architecture



```text

Web Browser

&#x20;   |

localhost:8080

&#x20;   |

GLPI Container

&#x20;   |

Docker Network

&#x20;   |

MySQL Container

