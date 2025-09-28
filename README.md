# CST8915 — Lab 3

## Demo and Repositories

[Video Demo](https://youtu.be/GybxZYjbGz4)

[Store Front](https://github.com/DunneDev/CST8915_lab3_store_front)

[Product Service](https://github.com/DunneDev/CST8915_lab3_product_service)

[Order Service](https://github.com/DunneDev/CST8915_lab3_order_service)

## Reflection Questions

**What challenges did you encounter when configuring environment variables in the
GitHub Actions workflow?**

It took several attempts to get the right URL format, but I never struggled to
figure out what was wrong. The console logs in the browser provided sufficient
insight for me to figure out my issues without any googling. The first issue I
noticed was that I left a trailing `/` and the end of the URL. The route in the
store front is coded as `${process.env.VUE_APP_PRODUCT_SERVICE_URL}/products`.
This caused the `/` to be added twice.

I also didn't include the `https://` scheme. This resulted in the website treating
the URL as a relative URL on the same domain. Once I added the scheme the URL was
properly treated as an external resource.

My final error was including the port in the URL. I initially didn't realize
that Azure binds the apps to standard web ports. Removing the ports fixed my
final issue and then the products loaded. Since I made the same changes to the
order service URL, it worked the first time.

**How does deploying microservices on Azure Web App Service differ from running
them locally?**

When running the services locally, you are limited by the resources of your machine.
Azure App Service provides automatic horizontal scaling. Azure will manage the
creation and destruction of instances of the application to meet the demand of
the traffic going to the site. The elastic nature of the managed service is not
possible when running the services locally on my machine.

**Why is it important to use environment variables for configurations in a
cloud environment?**

Using environment variables for configuration is important because different
environments require different configurations. For example, the URL of the
services is different in development and production environments. This lets us
use the same source code across all environments. It also makes it so that we can
change how our app is deployed without the need to modify the source code. Should
the URL of one of our services change, the only required change will be the
environment variables.
