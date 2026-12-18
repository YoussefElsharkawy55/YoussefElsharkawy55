# Youssef Amr Ahmed Elsharkawy

**Software engineer · Cairo, Egypt**  
Java, Spring Boot, C# and .NET · [LinkedIn](https://www.linkedin.com/in/youssef-amr-ahmed/)

I build APIs and connect business systems. Much of my work comes down to deciding when two records describe the same thing. I’ve mapped donation IDs between a donation platform and a CRM, and written regression tests to check that blank spreadsheet cells preserve existing employee data.

I also work on SAP Business One integration, including company access checks, database routing and PostgreSQL search.

## Backend projects

| Project | Failure to try | What protects the data |
| --- | --- | --- |
| [Employee Management API](https://github.com/YoussefElsharkawy55/employee-management-api) · Java, Spring Boot, PostgreSQL | Two editors update the same employee | A version check rejects the stale change. JWT scopes separate viewers and editors. |
| [Enterprise Integration Service](https://github.com/YoussefElsharkawy55/enterprise-integration-service) · ASP.NET Core, EF Core, RabbitMQ | The broker goes offline while a shop submits an order | SQLite stores the order and event together. A worker retries until the broker confirms delivery. |

Both repositories include Docker Compose examples, automated tests and synthetic data.

### [Receipt Sync](https://github.com/YoussefElsharkawy55/receipt-sync)

What happens if an API saves a receipt but the caller never gets the response? This Java 21 demo handles retries with synthetic data. [Read the implementation](https://github.com/YoussefElsharkawy55/receipt-sync/blob/main/ReceiptSync.java) or [see two amounts compete for the same ID](https://github.com/YoussefElsharkawy55/receipt-sync/blob/main/ReceiptSyncTest.java).

## Other projects

| Project | What to explore |
| --- | --- |
| [Vehicle Plate Management](https://github.com/YoussefElsharkawy55/Traffic_System) | Follow a traffic violation from the SQL Server data model to reporting queries. |
| [Eyes on Safety](https://github.com/YoussefElsharkawy55/Eyes-on-Safety) | Explore how our graduation team connected Python computer vision services with a Flutter client. |

I’m interested in backend, systems integration and full-stack engineering opportunities. [Get in touch on LinkedIn](https://www.linkedin.com/in/youssef-amr-ahmed/).
