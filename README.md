When the Analytics listener was stopped, Notification kept receiving and processing messages normally. Analytics' Ready count went up to 1 because the message waited in its queue, and when the listener was restarted it processed the backlog and Ready went back to 0.

![Fanout queues](screenshots/Lab8.notify%20&%20analytics.png)
![Fanout queues](screenshots/Lab8.orders&payments.png)