# Minimum Features Required for Roll-Out

## What core functionality does the system need?
- A robust set of contact/organization models to allow for rich relationships between the two, including C-to-O, O-to-C, etc. 
- A clean API using DRF (Django Rest Framework) to allow for other applications to hook into the CRM, such as a Django-powered website/CMS, to allow for user loggging/tracking, etc. 
- Should provide the ability to link users' social media accounts - or at least process the data that gets extracted when a user logs into the organization's website via social media. (basically endpoints to integrate data)
- Models to accommodate browser fingerprint processing, saving and eventual linking with a contact, and algorithms to match fingerprints to users. 

## What mistakes do we want to avoid?
- We do not want the CRM to be a CMS. Content management and website management by its nature is beyond the scope of the project. This project should be a standalone unit that can be set up either on an intranet or as a secondary project to the organization's website. 

## What great improvements do we want to make over existing systems?
- Lightweight is key. Civi-CRM (https://civicrm.org/) regardless of the platform (Drupal, Joomla, WordPress) is excruciatingly slow. We can do better.



