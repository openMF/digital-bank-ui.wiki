[Live version](https://www.enlistabank.com/). Ask credentials in mifos mailing list.   
[Current progress video](https://www.youtube.com/watch?v=qdAOkgvLDJs&t=5848s)

Future contributors can start by going through Fineract CN [project structure](https://cwiki.apache.org/confluence/display/FINERACT/Fineract+CN+Project+Structure#FineractCNProjectStructure-identity) and [API docs](https://izakey.github.io/fineract-cn-api-docs-site/).
Fineract CN is an evolving project, and more microservices can be added in the future, which can be used in the digital-bank. Also, go through use-cases [wiki page](https://github.com/openMF/digital-bank-ui/wiki/Use-Cases-&-Requirements) for the digital bank. This [issue tracker](https://github.com/openMF/digital-bank-ui/projects/1) features we might want in the future.
* Savings accounts activity uses mock data, which need to be changed to get data from Fineract CN once it has been implemented in Fineract CN.
* Loan accounts/product management, and mainly the accounting section (see Note below) are important features, and a lot more can be done with accounting.
* Currently Dashboard uses some mock data and needs to be constantly changed to be aligned with the current progress with the app. It is one of the most important parts of the app.
  * Dashboard should contain easy ways to monitor the most important parts of the app, namely customer activity, product information, pending tasks, frequently used features, accounting activity, etc.
  * Check out [these](https://uxplanet.org/six-unique-banking-back-office-designs-that-will-change-bankings-perception-of-the-world-12287f2025f9) UI inspiration for Admin dashboard.
* We do not have session persistence, which is a priority task.
* Google maps/leaflet + OpenStreetMap support for showing and location office addresses, customer addresses, etc.
* Translation support. For reference check [web-app](https://github.com/openMF/web-app)
* Email and SMS notifications.
* Writing unit tests. For reference check [fims-web-app](https://github.com/apache/fineract-cn-fims-web-app/)

**Note:** The original code for [fims-web-app](https://github.com/apache/fineract-cn-fims-web-app/) contains a few sections which haven't been implemented and can be used. Specifically, we have teller management, loan management, and accounting section code which can be reused. We don't need group management and employee management as they do not align with our requirements. Also, [web-app](https://github.com/openMF/web-app) has most of the accounting section fairly well implemented and can be used as a reference.
