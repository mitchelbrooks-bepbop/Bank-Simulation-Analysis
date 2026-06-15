System Overview and Process Flow

This project analyzes the operation of a bank branch using discrete-event simulation to evaluate customer
flow, service efficiency, and system congestion. The system represents the sequence of events a customer
experiences from arrival to departure while interacting with multiple service resources within the bank.

Customers enter the bank and first proceed to a sign-in station, where a bank employee assists them in
determining how to navigate the bank. After completing the sign-in process, customers are directed either
to the ATM service area or to the teller service area, depending on their service needs. Once the assigned
service is completed, customers exit the system. 


Two types of customers are modeled in the system. Basic-need customers typically require simple
transactions and are more likely to be routed to an ATM. Moderate-need customers usually require more
complex services and are therefore more likely to be directed to a teller. The time required for the sign-in
process depends on the customer type, reflecting differences in service complexity. However, the
execution times at the ATM and teller service areas are assumed to be independent of customer type.



Data Analysis Results

To ensure realistic system representation, a dataset that was assigned to our team containing 500
customers was analyzed to determine arrival patterns, customer composition, routing behavior, and
service-time distributions. The analysis showed that 10.4% of customers are classified as basic-need
customers, while the remaining 89.6% are moderate-need customers, indicating that the majority of
demand in the system is driven by customers requiring teller-related services.

Routing behavior following the sign-in process reflects these differences in customer needs. In our dataset
we found Basic-need customers are routed to the ATM 75% of the time and to the teller 25% of the time.
In contrast, moderate-need customers are routed to the ATM only 28.7% of the time, while 71.3% are
directed to a teller. This imbalance in routing probabilities suggests a higher utilization of teller resources
compared to ATMs.

Customer arrivals follow an exponential distribution with an average interarrival time of 63.48 seconds,
indicating a memoryless arrival process typical of walk-in service systems. The average service time was
estimated to be 58.70 seconds based on the fitted service-time data. Customer arrival times were best
modeled using an exponential distribution. Sign-in service times for both customer types were
best modeled using gamma distributions, which effectively capture the variability in customer interactions
at the sign-in station. Service times at both the ATM and teller service areas were
modeled using exponential distributions for both customer types. These results
support the distributional assumptions used in the simulation model.

Simio Model Overview

The bank system was implemented in Simio using 2 different entities to represent the basic and moderate
customer types. A Source Node named “CustomerArrival” was instated to represent how these customers
would randomly arrive into our Bank. We used the exponential distribution to represent the
interarrival times of our customers ensuring our model was accurate in how often customers would enter
our Bank. Additionally, our Source Node referenced a data table we created, titled “CustomerType”, in
which held our distinct Entity Types along with their respective mix in our model, their Sign In Time
distributions, and their respective probability of being assigned to either an ATM or a Teller after signing
in. Using this Data Table our source node was able to identify which entities would travel through our
model as well as using the customer mix column to assign which entities would be created, basic or
moderate, which was dependent on the representation we found earlier of our customer type mix.

3 servers were created to represent the Sign-In, ATM and Teller sections of our Bank. After arrival,
customers enter the sign-in server, where processing time is referenced through our created Data Table.
Depending on which customer type the entity is, the server references our table using the “Sign-In Time”
column which contains the respective sign-in time distributions to determine the processing
time in the server.

After completing the sign-in process, customers are routed probabilistically to either the ATM service area
or the Teller service area. These probabilities are encoded into our Connectors from the Sign-In server to
the ATM and Teller servers in which they reference our Data Table once again using the “ProbATM” and
“ProbTeller” columns to assign our entities path given their respective probabilities. Each service area is
modeled as a single queue feeding multiple parallel servers. The ATM service area consists of three
ATMs, while the Teller service area consists of four tellers. All queues operate under a
first-come-first-served discipline, and queue capacities are assumed to be infinite to avoid artificial
blocking. As stated earlier, processing times at the ATM and Teller server nodes were modeled using
exponential distributions for both customer types. Finally, after our customers exited 
either the Teller or ATM service area they were directed to our sink node titled “CustomerLeaving” in
which they exited and completed our model.

Critique of the Current System and Proposed Alternatives

Initial simulation runs of the current system reveal several performance concerns. Due to the high
proportion of moderate-need customers, teller resources experience heavier utilization, leading to
increased waiting times and longer overall customer stays in the bank. Additionally, the sign-in station
serves as a shared upstream resource for all customers, making it a potential bottleneck that can delay
customers regardless of their eventual service destination.

To address these limitations, two alternative scenarios were proposed and evaluated. In the first
alternative, Scenario A, two additional ATMs are added to the ATM service area. This increase in ATM
capacity is expected to reduce waiting times for customers routed to ATMs, particularly basic-need
customers, and to improve overall system flow by reducing congestion in that service area.

The second alternative, Scenario C, involves hiring in one additional sign-in employee and one additional
teller. This scenario targets two critical congestion points in the system. Increasing sign-in capacity is
expected to reduce delays at the system entry point, while adding a teller directly addresses the heavy
demand placed on teller services by moderate-need customers. Together, these changes are expected to
reduce the average time customers spend in the bank and decrease the average number of customers
present in the system.

The effectiveness of the original system and the proposed alternatives is evaluated using two key
performance measures: the average time a customer spends in the bank from arrival to departure and the
average number of customers present inside the bank. Comparative results for these scenarios are
presented and discussed in the subsequent sections of this report.

Scenario Analysis

Implementing our 2 new scenarios, A & C, we designed our experiment to warm up for 8.76 hours and
run for 87.6 hours creating 100 replications for each scenario. We compared the results to one another as
well as the base simulation of our model and we found that Scenario C provided a significant decrease in
average time our customers spent in our model as well as decreasing the average amount of customers in
our model at any given time.

Scenario A, which added 2 extra ATMs, proved to provide similar results to that of our Base Model in
metrics such as average time both our customer types spent in the bank, as well as the average number of
customers in our bank at any given time. We found that Basic Customers in scenario A spent an Average
time of 92.74 seconds throughout the entire model and Moderate Customers spent 118.42 seconds in the
same scenario. This is almost identical to our base model as Basic Customers spent 92.77 seconds on
average and Moderate Customers spent 118.422 seconds on average in the base simulation. The
comparisons for the differences in the distributions can be seen in Figures 7 & 8. Similarly we found that
in Scenario A the average number of customers in our bank at any given time was 1.8376, whereas in the
Base simulation we saw 1.8377 for the same metric. This small change from our base
simulation in Scenario A for these metrics is somewhat expected as our customer mix and model needs
reflect that an increase of ATMs would not assist the speed of our overall models processing time. In our
given model we find most of our traffic to be through the Teller Service Area as our customer mix
consists of almost 90% moderate customers who travel through this Teller Service area 71% of the time.
So the addition of these ATMs in Scenario A provide almost no assistance in decreasing the average time
spent in our model as well as the average amount of entities in our model as they are under utilized.

However, Scenario C proves to assist these same metrics significantly. In Scenario C we are provided
with one extra Sign-in employee as well as one more Teller. These additions account for our Basic
Customers to spend an Average time of 71.39 seconds in the bank and our Moderate Customers to spend
an average of 96.93 seconds. Compared to our base model we find that Basic Customers are spending 
close to 21.38 seconds less inside the bank and Moderate Customers are spending
21.49 seconds less. Similarly we found that in Scenario C the average number of customers in our bank at
any given time was 1.49, a 0.35 decrease from the Base simulation. These results were
expected as we stated earlier the Teller Service area receives the most traffic in our model given our
customer mix so providing an extra Teller in this server node as well as an extra sign-in employee should
help expedite the processing times in moving along customers through the Sign-in and Teller Service are
nodes.

Recommendations

After completing the experiments in our model and observing the results from our 2 scenarios compared
to each other as well as the base simulation, we recommend that our Bank adopt a strategy similar to that
of Simulation C if they are looking to reduce average time customers are spending in the bank and the
average amount of customers in the bank at any given time. Adding another Sign in employee and another
Teller employee proved to be the best strategy as for our given dataset and model we saw increased traffic
and bottleneck flow through the Teller server node, thus we would expect that any assistance in that
server would help our performance metrics. The additional Sign-in employee is also expected to help
these metrics as all of our customers must travel through this node before being assigned to either the
ATM or Teller node so with traffic guaranteed through the Sign-in server any additional help
would almost guarantee a boost in our metrics.
