# Activity 7 – Compare Monolithic and Microservices Architectures

| Criteria | Monolithic Architecture | Microservices Architecture |
|---|---|---|
| Structure | One integrated application | Independent services |
| Deployment | Deploy the application as one unit | Services can be deployed independently |
| Scaling | Often scale the application as a whole | Scale selected services |
| Fault isolation | A failure may affect more of the application | Can isolate failures when designed well |
| Development complexity | Often simpler to start | More distributed-system complexity |
| Technology flexibility | Usually more uniform | Services can use different technologies |

## Recommendation
For the initial version of this Online Food Ordering System, I would choose a monolithic architecture because it is simpler to develop, test, and deploy as a student project. If the application grows and individual functions such as orders or payments need independent scaling and deployment, it can later be divided into microservices.
