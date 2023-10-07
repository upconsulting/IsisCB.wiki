# Tenant System Architecture

## Public Site

### Include all projects toggle
The toggle to include/exclude all project data sets a cookie called `cbexplore-<tenant-id>-include-all-tenants` where `<tenant-id>` is replaced with the tenant id that is also used in the URL of the current tenant. A middleware class in the tenant app reads this cookie and sets a property `include_all_tenants` on the request object to be used in all views.