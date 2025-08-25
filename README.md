# Notification Service

## Description
Sends email and optional SMS notifications for account and transaction events.

## Technologies
- Java 17
- Spring Boot
- Spring Boot Starter Mail
- Maven

## Features
- Send email on successful transaction
- Send email on failed login attempts
- Send email after multiple failed login attempts
- Can extend to SMS notifications

## Endpoints
- `POST /notifications/email` → Send email notification
