---
title: "About Me"
date: 2023-03-15T10:30:00+05:30
draft: false
menu:
  main:
    name: "About"
    weight: 1
layout: "about"
description: "Learn more about me and my background"
---

I'm Antoan Yosifov, based in Austria. Software development is a long term interest that I pursue alongside my professional work.

Between 2023 and 2025 I completed the Back End Software Engineering program at SoftUni with Java as the main language, finishing every module with the highest grade (6.00/6.00). I took the program while working full time, and during the same period I relocated to Austria and continued improving my German.

The projects on this site were developed during and after the program.

**BrainDissecting** is a server rendered web application built with Java, Spring Boot and Thymeleaf. It integrates the DOAJ API to import open access scientific articles and uses role based access control so administrators and moderators can review and curate the content.

**TravelHub** is a real time single page application built with Angular and Firebase. It covers authentication, profile management and data ownership rules, with a reactive interface based on Angular Signals and RxJS.

**House of Chaos** is a production web shop for antique furniture, made up of an Angular client, a Spring Boot REST API and a separate Spring Boot microservice for product reviews. Authentication is stateless, using JWT with HttpOnly refresh tokens, and access is role based. The system runs on AWS: the client is served through S3 and CloudFront, the services run as Docker containers on EC2 behind nginx, and data is stored in RDS MySQL. Deployment is automated with GitHub Actions using OIDC, so the pipeline needs no static credentials.

Across these projects my focus has been on clean structure, reliable data handling and systems that are straightforward to operate and maintain.
