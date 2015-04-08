# Intro

Historically, CartoDB URLs were based on a `username.cartodb.com/PATH` schema. When Multiuser accounts were introduced, an alternate schema `organizationname.cartodb.com/u/username/PATH` was built alongside the "classic" one. Both schemas introduce some problems for opensource and/or custom installs of the platform, as they require DNS changes each time a new user or organization is added.

Subdomainless urls are the answer to this problems. Modifying some configuration settings, any CartoDB installation can be setup to work with a new schema, `cartodb.com/user/username/PATH`.

This page details the steps to make it work and the limitations it has.

# Configuration changes

- For a default installation, `app_config.yml` contains this relevant values:
```ruby
  session_domain:     '.localhost.lan'
  subdomainless_urls: false
```

- To activate subdomainless urls, change to (notice the removed starting dot from `session_domain`: 
```ruby
  session_domain:     'localhost.lan'
  subdomainless_urls: true
```

As with other configuration changes, Rails application must be restarted to apply them.

- Non-default HTTP and HTTPs ports can also be configured here for REST API calls, with the following `app_config.yml`attributes:
```ruby
  # nil|integer. HTTP port to use when building urls.
  # Leave empty to use default (80)
  http_port:     
  # nil|integer. HTTPS port to use when building urls.
  # Leave empty to use default (443)
  https_port:    
```

 
# Limitations

If you leave the dot at `session_domain` having subdomainless urls, you will be forced to always have a subdomain. Any will do, but must be present. If you remove the dot it will work as intended without any subdomain.

When subdomainless urls are used, **organizations will be ignored from the urls**. In fact, typing `whatever.cartodb.com/user/user1` and `cartodb.com/user/user1` is the same. The platform will replicate the sent subdomain fragment to avoid CORS errors but no existing organization checks will be performed. You should be able to use them, assign quota to the organization users, etc.


# Developer info

To support this options, you **should not** use standard Rails `_url` and `_path` routing helper methods. Instead, you have available this methods:

```ruby
# Warning, if subdomains are allowed includes the username as the subdomain,
#  but else returns a base url WITHOUT '/u/username'
CartoDB.base_url(subdomain, org_username=nil, protocol_override=nil)
```
```ruby
# Helper method to encapsulate Rails full URL generation compatible with our subdomainless mode
# @param context ActionController::Base or a View or something that holds a request
# @param path String Rails route name
# @param params Hash Parameters to send to the url (Optional)
# @param user User (Optional) If not sent will use subdomain or /user/xxx from controller request
CartoDB.url(context, path, params={}, user = nil)
```
```ruby
# Helper method to encapsulate Rails URL path generation compatible with our subdomainless mode
# @param controller ActionController::Base
# @param path String Rails route name
# @param params Hash Parameters to send to the url (Optional)
CartoDB.path(controller, path, params={})
```

`CartoDB.base_url` Only generates the hostname and path up until `/user/xxxx` or `/u/xxxx`, so it is meant for scenarios when you want only the hostname, or wish to do some advanced URL crafting (usually concatenating with a `CartoDB.path`). Its syntax is less smart than `.url` and `.path`, so use with care.

`CartoDB.url` Generates a full URL. If you don't care or want to support multiuser, `user` param can be ignored, but if must be compatible with multiuser you have to specify a `User` instance (which most times will be `current_user`).  By specifying the `User` instance, it will check if the user belongs or not to an organization and craft the appropiate URL.
This is the recommended function to use when doing tasks like building Rails `forms`, performing `redirect_to` calls and similar tasks.

`CartoDB.path` Generates a URL path **after** the `/u/xxxx` or `/user/xxxx` fragment (e.g. `cartodb.com/u/USER/ACTION/ID` -> `ACTION/ID`). 
This is useful when you already have the hostname somewhere else (e.g. CartoDB's javascript libraries store the logged in user hostname at `user_data.base_url` and use it as a base for many URLs).

# References

[Requisites doc](https://github.com/CartoDB/cartodb/wiki/Domainless-URLs-Requirements-doc)