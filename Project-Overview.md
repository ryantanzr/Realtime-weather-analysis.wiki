Another exploratory project into the data engineering ecosystem, this round I'm taking it up a notch by introducing myself to 2 new components from the Apache ecosystem: Kafka and Cassandra. This ELT pipeline would be iterative in nature as I aim to hit the following milestones:

## Stage One (Extraction, Ingestion, Loading)
1. Learning/preparation milestone
    * Understand the purpose of Kafka and Cassandra in relation to the overview of building pipelines
    * Refine my fundementals by learning best practices and procedures
2. Design milestone
    * Draft the pipeline flow (To be shown in learnings page)
    * Design the airflow dag, orchestration details and Kafka topics
3. Implementation
    * Write the code
    * See how it all comes together
4. Reflection & extras
    * Now that I have a robust pipeline, I can consider looking into computation and consumption phases as I would have covered the ingestion and storage phase properly by then.
    * Reflect on the learnings and see where I can go from there.

* Reflections: This stage was admittedly damn tiring as I spent alot of time finding the right libraries and I had to learn some extra things in airflow and docker to properly containerise and deploy my application. I learnt alot about Kafka and Cassandra and I am definitely comfortable with Kafka right now. I have yet to feel the power of Cassandra so I need more time and development with Cassandra's use in this project to get a feel of the project.
* Extra timing: After consulting with a friend in the industry, I have a clearer direction and I feel happy that I'm walking the right road. I do need more practice and I'm sure I will succeed if I continue at this pace. Talking to him has heavily influenced the next stage of this project as I've made the decision to deepen this project, learning and applying the concepts a DE must know.

## Stage Two (Computation, Consumption and logging)

1. Learning/Preparation
    * Learn what is CDC, a chosen visualisation software and a data lake of my choice.
    * Figure out various ways to log and debug at different parts of the pipeline to exert FULL control over where my data is going.
    * Learn more about the logging library
2. Design
    * Scale up Kafka topics to the original 2
    * Design and breakdown the original DAG to smaller parts, following single-responsbility principle
    * Tie-in the enrichment and standardisation stages from project 1 to showcase CDC
    * Redesign the cassandra table to have more so as to get a better understanding of how it works
    * Have a listener dag to have data-driven events (to-go hand in hand with cassandra)
3. Implementation & Reflection
    * Have the computation stage use pandas for now
    * Have the visualisation and data lake be part of the consumer stage
