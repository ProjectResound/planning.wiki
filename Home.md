# What is Resound?
A suite of applications to help with the storage, management, and distribution of digital audio.

The goal of the project is that it's plug-and-play with existing systems, and is easy to use for any user in any given organization. This is a Knight funded project built by SCPR in collaboration with NYPR, WHYY, and NPR-DS.

## Resound API
A Rails 5 API that acts as a central hub for all backend activities.  All the other Resound client apps connect to Resound API

[repo](https://github.com/ProjectResound/resound-api)

## Resound Store + Manage
The app that lets users upload audio to be transcoded and saved on an S3-compatible storage system.

[repo](https://github.com/ProjectResound/store-upload)

[README](store_manage)

## Third party requirements
* Docker
* [Auth0](auth0)