# Web and Javascript environment 

The web tier is based on HTML5 and Javascript via the [AngularJS](https://angularjs.org/) framework.  The cloud browser is primarily designed as a single-page app, communicating to the 'mid-tier' environment through RESTful URLs and JSON.

## Docs and Intros

* Great intro to basics [here](http://weblogs.asp.net/dwahlin/video-tutorial-angularjs-fundamentals-in-60-ish-minutes)
* Message Center Service docs [here](http://ngmodules.org/modules/message-center)
* Angular reference [here](https://docs.angularjs.org/guide)
* Angular JS API docs [here](https://docs.angularjs.org/api)

# Mid-tier environment

The mid-tier uses the [Grails](https://grails.org/) framework, and rests on top of [Jargon](https://github.com/DICE-UNC/jargon) and [Jargon-Extensions](https://github.com/DICE-UNC/jargon-extensions), as well as other related libraries.

The mid-tier is RESTful, though distinct from the formal iRODS REST API.  It keeps state, is much finer grained, etc.  The mid-tier, through Jargon, can communicate directly to iRODS.  The web tier communicates to the mid-tier through REST and JSON.  Though loosely coupled in terms of protocol, they cooperate in terms of logic and services, including server side state-keeping and caching of expensive data.

## Docs and Intros

* Grails User Docs [here](https://grails.org/single-page-documentation.html)

## Notes for developers

* Setting up development [environment](https://github.com/DICE-UNC/irods-cloud-browser/wiki/Developer-Environment-Setup)