# Service Query
A client should be able to find out what services are available:

    int o2_service_count(); // return the number of services
    int o2_get_services(int maxlen, char **services); // copy service names into services

A count is returned from `o2_get_services`. The strings copied to services must be eventually freed with `O2_FREE()` as they are copied to the heap. (Services might disappear and be deallocated, which is why `o2_get_services()` has to make copies.)

# Service Properties
A client should be able to add attribute/value properties to services:

    int o2_service_property_set(const char *service, const char *attribute, const char *value);

The service property is transmitted to all other o2 processes, and can be queried by clients:

    char *o2_service_property_get(const char *service, char *attribute);

Gets a property from a service. If the service or its property do not exist, NULL is returned. If a string is returned, it must be freed eventually with `O2_FREE()`.

# Queries

O2 messages should allow one to query properties of other services and processes:

    /service/_process reply-to    -- send the process name (also a service) to reply-to (a path)
    /process/_rtt reply-to        -- send the clock-sync round trip time for this process to reply-to (a path)


