![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

# List of 'type' of manoeuvres for MapmyIndia Route API response.

| Type	| Description | 
| ---- | ---- | 
| turn	| a basic turn into direction of the  modifier | 
| new name	| no turn is taken/possible, but the road name changes. The road can take a turn itself, following modifier . | 
| depart	| indicates the departure of the leg | 
| arrive	| indicates the destination of the leg | 
| merge	| merge onto a street (e.g. getting on the highway from a ramp, the  modifier specifies the direction of the merge) | 
| on ramp	| take a ramp to enter a highway (direction given my  modifier) | 
| off ramp	| take a ramp to exit a highway (direction given my  modifier) | 
| fork	| take the left/right side at a fork depending on  modifier | 
| end of road	| road ends in a T intersection turn in direction of  modifier | 
| use lane	| Deprecated replaced by lanes on all intersection entries | 
| continue	| Turn in direction of  modifier to stay on the same road | 
| roundabout	| traverse roundabout, if the route leaves the roundabout there will be an additional property  exit for exit counting. The modifier specifies the direction of entering the roundabout. | 
| rotary	| a traffic circle. While very similar to a larger version of a roundabout, it does not necessarily follow roundabout rules for right of way. It can offer rotary_name and/or rotary_pronunciation parameters (located in the RouteStep object) in addition to the exit parameter (located on the StepManeuver object). | 
| roundabout turn	| Describes a turn at a small roundabout that should be treated as normal turn. The modifier indicates the turn direciton. Example instruction:  At the roundabout turn left. | 
| notification	| not an actual turn but a change in the driving conditions. For example the travel mode or classes. If the road takes a turn itself, the  modifier describes the direction | 
| exit roundabout	| Describes a maneuver exiting a roundabout (usually preceeded by a  roundabout instruction) | 
| exit rotary	| Describes the maneuver exiting a rotary (large named roundabout) | 


For any queries and support, please contact: 

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite) 
Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)
[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)
Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://www.mapmyindia.com/api/index.php#f_cont)
Need support? contact us!

![](https://www.mapmyindia.com/api/img/icons/blog.png)
[Blog](http://www.mapmyindia.com/blog/)
Read about the latest updates & customer stories


> © Copyright 2019. CE Info Systems Pvt. Ltd. All Rights Reserved. | [Terms & Conditions](http://www.mapmyindia.com/api/terms-&-conditions)
>  Written with [StackEdit](https://stackedit.io/) by MapmyIndia.