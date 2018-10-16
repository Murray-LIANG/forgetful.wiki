# Redis vs Zookeeper

Redis is fast; really, really fast. It is also immediately consistent, so it's good for
fast moving data sets. The downside is that, running on one server, if it fails then you
lose write access until another server takes it's place. Replacing the server is a manual
operation unless you automate it yourself. (You can still get read access to your data if
you configure a slave instance).

Zookeeper also features immediately consistency. It's not half as quick, but it will 
recover automatically (where possible) in the face of failure, so if you need continuous 
write access, even when your servers fail on you then you'll want to use Zookeeper.

My advice is, use zookeeper for **coordination**: tracking which nodes are active, leader 
election amongst a group, etc. Use redis for datasets that need fast writes but where the 
occasional outage isn't a disaster. Hit counters for web pages for example.