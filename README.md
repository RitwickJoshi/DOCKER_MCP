<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Data Engineering with Postgres & Docker MCP

**Project Link:** [View Project](http://learn.nextwork.org/projects/mcp-data-engineer1)

**Author:** Ritwick Joshi  
**Email:** ritwickjoshi@gmail.com

---

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer1_er-diagram-screenshot)

---

## Introducing Today's Project!

In this project, I'm going to connect Docker to PostgreSQL using MCP. PostgreSQL is a Object Relational Database Management System. Docker is a platform that allows you to package an application and all its "dependencies" (libraries, settings, and code) into a single, lightweight unit called a container.

### Key tools and concepts

The key tools I used include: 

Cursor (AI Code Editor): I used this as the primary interface to write code and control your environment through natural language.

Model Context Protocol (MCP): The "bridge" technology that allowed Cursor to step outside of just reading files and actually interact with my system (running Docker and querying Postgres).

Docker Desktop: Used for containerization. I learned how to spin up a fully isolated PostgreSQL database without installing it directly on your Mac.

PostgreSQL: The database engine where I built schemas, managed users, and (eventually) analyzed large datasets.

UV: I used this to manage the MCP server environments and handle Python version dependencies. 
Key concepts I learnt include containerization and port mapping, MCP Server Configuration, Network Resolution, Dependency Management, and Schema Design. The most important thing I learned wasn't just how to use these individual tools, but how to automate them rather than do them manually

### Challenges and wins

This project took me approximately 1 week to complete. The most challenging part was the engineering hurdles cleared were:

Python versioning conflicts with uv.

Network resolution issues (the localhost vs 127.0.0.1 dance).

MCP permission errors and pathing.

It was most rewarding to solve the real-world data engineering problems. 

With the skills I've learnt, I want to build my own Docker container with my own data for all the applications and create a sophisticated application tracking system with AI capabilities and a chatbot. 

### Why I did this project

I did this project today to learn how to connect Docker & Postgresql using MCP and Cursor AI. Another database skill I want to learn is how to manipulate using AI chatbot. 

---

## Setting Up Docker and UV

In this step, I'm setting up my development environment by installing Docker Desktop and uv. Docker Desktop will help me run and manage a PostgreSQL database in a container, ensuring it remains isolated from my host system. UV is a lightning-fast Python package manager that I will use to run the MCP servers that connect my AI editor (Cursor) to my database and tools.

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer1_8h9i0j1k)

### What's Docker and why containers?

We use a Docker container to install PostgreSQL. This is important because containers act as mini-computers, and I don't have to install anything, which helps keep the system clean.

### Verifying installations

The tools I set up in my environment were UV, PostgreSQL, and Docker. I confirmed they were installed correctly by checking their version, and for PostgreSQL, by running the command `docker ps`. 


---

## Connecting MCP Servers

In this step, I'm going to install MCP servers, which are programs that help Cursor work with PostgreSQL and Docker. Without MCPs, Cursor can only work with a standard AI model and read and edit files. With MCPs, Cursor can start Docker containers and run SQL queries.

### Python project setup

The command uv init set up a Python project because it initializes the folder with the necessary files for the MCP protocol. The files created include pyproject.toml, which tracks dependencies; .gitignore, which excludes files from Git; README.md, for project documentation; and main.py, my main Python file.

### Installing Docker MCP

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer1_mcp-config-screenshot)

---

## Building My Database

In this step, I'm going to use the Docker MCP to create PostgreSQL in a container and the PostgreSQL MCP to create a database using cursor AI.

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer1_postgres-container-screenshot)

### Database security

Every PostgreSQL database includes a default superuser account with permission to read and write all data. I created an application user to connect to the database with limited privileges. This is a security best practice because it limits damage, adheres to the principle of least privilege, and separates admin tasks from day-to-day application operations. 

### Loading demo data

I loaded demo data by running an SQL query in a Docker container running a PostgreSQL server with a database named demo. The dataset contains 40,000+ rows of e-commerce data spanning customers, products, orders, and other attributes.

### Verifying and visualizing the database

I verified my database by asking Cursor to create a mermaid diagram of the demo database. The Mermaid ER diagram shows tables as Entities, columns as Attributes, and relationships as Crow's Foot notation.

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer1_er-diagram-screenshot)

---


<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Data Engineering with DBT MCP

**Project Link:** [View Project](http://learn.nextwork.org/projects/mcp-data-engineer2)

---

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer2_dbt1l2m3n)

---

## Introducing Today's Project!

In this project, I am building a production-ready data pipeline to transform raw application data into actionable insights using dbt and PostgreSQL. dbt is a framework that allows me to write, test, and document SQL transformations as code, acting as the "T" in the ELT process. A data transformation is the process of converting messy, raw data into a structured format—like using CTEs and window functions to create a customer_analytics model.

I verified my PostgreSQL Docker container was running via docker ps and linked it to dbt using profiles.yml and mcp.json. My model segments 2,000 customers, revealing that 1,115 are "regular" and 868 are "occasional". I added dbt tests to catch quality issues, such as a previously failing lifetime_value test, ensuring the data is accurate.

### Key tools and concepts

In this project, I mastered several key tools and concepts essential for modern data engineering. I learned that dbt (Data Build Tool) serves as the "T" in the ELT process, allowing me to transform data already loaded into a warehouse using modular SQL instead of manual scripts. I utilized Docker to run a PostgreSQL container, which acted as my compute engine and data storage. Key technical concepts I implemented included CTEs for logical organization, Aggregate functions for calculating metrics like lifetime value, and Window functions to rank customer preferences. I also learned the importance of dbt tests, such as unique and not_null, to ensure data quality and catch issues like the initial failure in the lifetime_value column.

### Challenges and wins

This project took me approximately two weeks to complete on February 6, 2026, as I moved through the stages of environment setup, model development, and testing. The most challenging part was resolving the data quality issues, specifically the initial failure of the lifetime_value — not_null test, which required me to refine the model logic to ensure every customer record was complete and accurate. It was most rewarding to see the "All tests passed" status with 7/7 validations successfully completed, confirming that my customer_analytics view was production-ready and provided clear insights into my 2,000 customers.

With the skills I have developed, I aim to build more complex data pipelines that integrate advanced machine learning models, leveraging my Master's degree in Big Data and my professional focus on data analytics to solve real-world business problems. I aim to use these dbt and Docker skills to strengthen my profile for senior data engineering roles. 

### Why I did this project

This project successfully met my goals by providing a hands-on application of Data Engineering tools like dbt and SQL, which are central to my career objectives. By resolving the data quality issues and materializing the customer_analytics view, I have demonstrated the ability to build a reliable, production-ready pipeline that delivers clear business insights, such as identifying that my Platinum tier members are the most active "regular" customers.

---

## Setting Up DBT

In this step, I'm setting up DBT, an open-source command-line tool that helps data analysts and data engineers transform data in their warehouses by turning raw SQL queries into tested, documented data models. The DBT MCP will let me organize and transform my SQL data using natural language, build a custom analytics model, run data quality tests, and create DBT documentation. 

### Verifying PostgreSQL

To use dbt, we first need to run a data warehouse or database (e.g., PostgreSQL) because dbt does not store data itself; it only transforms existing data. I verified that my PostgreSQL container is running by running docker ps to confirm the status is "Up" and by checking the logs to confirm it is "ready to accept connections."

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer2_dbt2c3d4e)

### Initializing DBT

Running dbt init created a project directory structure containing my dbt_project.yml file, a models/ folder for my SQL transformations, and a profiles.yml file to manage my credentials. I configured the connection settings to use the PostgreSQL adapter, with the host set to localhost, the port to 5432, and the credentials set to app/app to securely bridge dbt with my running Docker container.

---

## Connecting DBT MCP

I configured the DBT MCP by adding the dbt server to my mcp.json file, ensuring the executable path points to my dbt installation. The configuration includes the paths to my demo folder (DBT_PROJECT_DIR) and my profiles.yml file (DBT_PROFILES_DIR) because these environment variables allow the Model Context Protocol to locate my project logic and database credentials, effectively enabling my AI tools to see, understand, and run my data models directly.

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer2_dbt6g7h8i)

---

## Building My First DBT Model

### What is a DBT model?

In this step, I'm creating a dbt model. The model will transform raw source data from my PostgreSQL "public" schema into clean, modular, and well-structured tables or views. This is different from a regular SQL query because a standard SQL query is a static script that I have to run manually, whereas a dbt model uses "ref" functions to automatically manage dependencies, can be tested for data quality, and is wrapped in a framework that handles the boilerplate DDL (like CREATE TABLE statements) for me.

### My model uses:

I initialized my data environment by setting up dbt alongside PostgreSQL on Docker. To me, dbt is the "T" in ELT; it doesn’t store data but transforms it inside my warehouse. I verified that my Postgres container was running by running docker ps to confirm the status was "Up" and by checking the docker logs to confirm it was "ready to accept connections."

Running dbt init created my project structure, including the dbt_project.yml and a models/ folder. I configured my profiles.yml with the host localhost, port 5432, and credentials app/app to link dbt to my container. I also updated my mcp.json with these paths so my AI tools can execute models directly.

My customer_analytics.sql model uses CTEs to organize logic into readable blocks. I use aggregate functions, such as sum(total_amount), to calculate lifetime value. Window functions help rank data, such as finding a user's favorite category. Unlike raw SQL, dbt manages these dependencies automatically as code.

### Running the transformation

I ran the dbt model by triggering the DBT MCP to process customer_analytics.sql, materializing the results as a view in app.customer_analytics. The output showed a total of 2,000 customers, with the majority falling into the "regular" (1,115) and "occasional" (868) segments. An insight I learned is that while Platinum members dominate the "regular" segment (303 customers), we currently have zero VIPs, meaning no one has hit the 15-order threshold yet. This transformation successfully consolidated data across customers and orders, highlighting that our most loyal users are currently "regular" Platinum and Gold members.

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer2_dbt1l2m3n)

---

## Testing Data Quality

In this step, I'm adding dbt tests, which are automated assertions written in YAML or SQL that validate the integrity and quality of my data models during the transformation process. Tests are important because they catch data quality issues like missing values (nulls), duplicate records (non-unique keys), and invalid relationships between tables (broken foreign keys) before they reach the final reports.

For my project, I can apply these specific tests:

Unique: Ensures customer_id is never duplicated in the final view.

Not_null: Guarantees every customer has an email address attached.

Accepted_values: Validates that my tier column only contains 'Bronze', 'Silver', 'Gold', or 'Platinum'.

By integrating these, I move from just "writing queries" to building a production-ready pipeline that mirrors the high standards of companies like Airbnb and GitLab.

### Adding tests to schema.yml

I added tests to schema.yml, including generic tests for customer_id, email, lifetime_value, total_orders, and customer_segment. The not_null test ensures that critical fields, such as customer_id and email, never contain empty values, which would break my downstream analysis. The unique test checks that each customer_id appears only once, preventing data duplication that would artificially inflate my total customer count. The accepted_values test validates that the customer_segment column strictly contains only the predefined categories: 'inactive', 'occasional', 'regular', or 'vip'.

By implementing these, I ensure my model remains reliable even as the underlying raw data changes.

![Image](http://learn.nextwork.org/serene_silver_wise_bear/uploads/mcp-data-engineer2_dbt5o6p7q)

### Fixing the failing test

The test that failed was lifetime_value — not_null, which previously indicated that some customer records were missing spending data. I fixed the failing test by rebuilding the model and ensuring the join logic correctly handled null values, likely by ensuring my aggregation or source data was properly validated. After rerunning the model and tests, the output confirmed that 7/7 tests passed successfully, including the fix for lifetime value.

The final validation shows that the customer_analytics model is now robust and production-ready. The data confirm that, among 2,000 customers, our largest group remains the regular segment, with 1,115 members. Interestingly, our Platinum tier is the most active, contributing 303 regular customers.

---
