# ****Scope****

**Network Architecture Flow of Wordpress running on GCP**

# High Level Design

The proposed design is to connect the Wordpress on-premise DC to two POP with Google out of us-west2 (in proximity to San Francisco) and asia-northeast1 (Tokyo) via Dedicated Interconnects with 100G circuits (redundant , two circuits from Wordpress DC to us-west2 and asia-northeast1) which will provide  optimal performance to the customers out of San Francisco and Tokyo as compare to other region and to allow for the max scale on the peak days of each month along with expected growth of active users each month and a Shared VPC Deployment Model is recommended which will allow the Multi-region deployment

# Low Level Design

The host project will have two service projects attached and two regional subnets (us-west2 and asia-northeast1) and enable private access on them. Each service project will be leveraged for deploying GKE resources per region.
* Two cloud routers will be used in host project in each region to land the Interconnects. 
* GCLB HTTP(S) LB with CDN and Cloud Armor (for DDOS Service)  will be used in host project which will have backends (Istio Ingress) in both us-west2 and asia-northeast1

# Routing
Ingress Based on the source traffic , GCLB will redirect the traffic to it's closest regional backends and CDN will optimize the response time for similar queries.

GCP Cloud Connect (Wordpress on-prem , Google Dedicated Interconnect)
1. Cloud Routers (us-west2 and asia-northeast1) will be built in the host project running BGP to Wordpress on-prem
2. Advertise the assigned block to the subnet in us-west2 and asia-northeast1 to Wordpress on-prem 
3. Advertise the Wordpress Database Servers subnet to us-west2 and asia-northeast1 cloud routers 
4. Default route 0.0.0.0/0 will be pointed to Google Internet Gateway
5. BGP MED can be used to bi-directional routers for primary and secondary path, but the recommend solution to use ECMP (which will be based off five tuples ) 

# Firewalling 

By default the egress traffic will be allowed from the GCP instances/resources; however, an ingress FW rules will be required to allow on-prem Wordpress DB Server to communicate with GKE resources, a tag based Fw rules is recommended for micro segmentation.









