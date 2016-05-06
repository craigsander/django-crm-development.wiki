# Minimum Features Required for Roll-Out

## What core functionality does the system need?
- A robust set of contact/organization models to allow for rich relationships between the two, including C-to-O, O-to-C, etc. 
- A clean API using DRF (Django Rest Framework) to allow for other applications to hook into the CRM, such as a Django-powered website/CMS, to allow for user loggging/tracking, etc. 
- Should provide the ability to link users' social media accounts - or at least process the data that gets extracted when a user logs into the organization's website via social media. (basically endpoints to integrate data)
- Models to accommodate browser fingerprint processing, saving and eventual linking with a contact, and algorithms to match fingerprints to users.
- Objects should have UUIDs separate from internal IDs for the sake of integration with other services and frameworks.

## What mistakes do we want to avoid?
- We do not want the CRM to be a CMS. Content management and website management by its nature is beyond the scope of the project. This project should be a standalone unit that can be set up either on an intranet or as a secondary project to the organization's website.
- We do not want to reinvent the wheel with peripheral applications. The system should be a very clean CRM. It's not a project management system, it's not a set of to dos; it's simply the management of people and organizations and the ability to draw insights from the connections and data therein. Integrations should be considered wherever possible (ToDoIst, Toggl, Basecamp, etc)
- We do not want Generic Foreign Keys anywhere. They're clumsy and not friendly later when searching. Clear relationships with a join table should be used when possible. For example, to link Organization to Contacts, there should be an Org Model, a Contact model, and an O-to-C model with orgFK, cFK and perhaps a JSON datafield for flexible additional information.


## What great improvements do we want to make over existing systems?
- Lightweight is key. Civi-CRM (https://civicrm.org/) regardless of the platform (Drupal, Joomla, WordPress) is excruciatingly slow. We can do better.



