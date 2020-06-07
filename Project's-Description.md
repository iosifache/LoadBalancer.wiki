The project simulates a load balancer, implementing the **software** (for both load balancer and server) and setting up the **infrastructure** on which the software runs.

Its main components are the following:
- the **load balancer**, offering artificially generated requests to servers to be processed
- two **servers**, processing the requests from the load balancer and returning the result to him
- one **development environment**, building the project and offering updates when requests

The **software, that is detailed in the sections [The Load Balancer](The-Load-Balancer) and [The Servers](The-Servers), run on a _VMware_ infrastructure of virtual machines, configured for this scenario according to the section [Virtual Infrastructure](Virtual-Infrastructure).