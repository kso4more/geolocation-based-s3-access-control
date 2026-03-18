# README

# 🌍 Geolocation-Based Multi-Factor Access Control (AWS S3)

A web-based system that combines identity authentication and geolocation verification to control access to cloud-stored resources on AWS S3.

---

## 📌 Overview

This project implements a multi-factor access control mechanism by combining:

- Account/password authentication
- Geolocation verification (GPS-based)
- Role-based access control

The system follows **Zero Trust principles**, where access is not granted based on a single factor but requires continuous verification of both identity and location.

---

## 🧠 Motivation

Traditional network security models often assume that authenticated users can be trusted once inside the system, which increases the risk of data leakage.

This project explores a more secure approach by integrating:

- Multi-factor authentication (MFA)
- Location-based access control
- Fine-grained permission management

---

## 🏗️ System Architecture

User → Web App (AWS Amplify) → Authentication → Geolocation Check → Access Decision → S3 (via presigned URL)

---

## 🔐 Access Control Workflow

1. User logs in with username and password
2. If authentication succeeds:
    - The system retrieves user location using `navigator.geolocation`
3. The system validates:
    - User identity (role/permission level)
    - User location (geographic constraints)
4. If both checks pass:
    - A **presigned URL** is generated for S3 access (valid for 12 hours)
5. Otherwise:
    - Access is denied

---

## 📍 Geolocation Verification Methods

### Method 1: Distance-Based Validation

- Predefined allowed location: `(access_x, access_y)`
- Threshold distance defined
- Access granted if: distance(user_location, allowed_location) < threshold

---

### Method 2: Polygon-Based Validation

- Load predefined geographic region (shapefile)
- Use `turf.booleanPointInPolygon()` to check if user is inside allowed area
- Access granted only if user location is within the region

---

## 👤 Role-Based Access Control

The system supports multiple user roles:

- **Low-privilege user** → access to limited resources (e.g. `pic1`)
- **High-privilege user** → access to extended resources (e.g. `pic1`, `pic2`)

---

## ☁️ AWS Integration

- **Amazon S3** → file storage
- **Presigned URLs** → secure, temporary access
- **AWS Amplify** → web application hosting

---

## 🔐 Security Design

- Combines **identity + location** as multi-factor authentication
- Uses **presigned URLs** to avoid exposing credentials
- Implements **time-limited access (12 hours)**
- Follows **least privilege principle** based on user roles

---

## ⚠️ Limitations

- Geolocation depends on user consent (`navigator.geolocation`)
- Accuracy varies depending on device and environment
- Location checks can potentially be bypassed (e.g. spoofing or VPN)

---

## 🎯 Key Learnings

- Designing multi-layer access control in cloud systems
- Trade-offs between usability and security
- Limitations of geolocation as a security factor
- Applying Zero Trust principles in practice

---

## 🚀 Demo Scenarios

- Correct credentials but invalid location → access denied
- Incorrect password → access denied
- Low-privilege login → limited access
- High-privilege login → full access

---

## 📌 Notes

This project focuses on demonstrating secure access control design rather than production-ready deployment.