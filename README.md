# Creator Connect Backend API Documentation

This document provides a comprehensive overview of all available API endpoints, their request/response formats, authentication requirements, and the general flow of the backend server. This guide is intended to help frontend developers and bots integrate seamlessly with the backend.

---

## Table of Contents
- [Authentication](#authentication)
- [User Management](#user-management)
- [Asset Management](#asset-management)
- [OTP Services](#otp-services)
- [File Uploads](#file-uploads)
- [General Flow](#general-flow)
- [Error Handling](#error-handling)
- [Environment Variables](#environment-variables)

---

## Authentication

All protected endpoints require a valid JWT token in the `Authorization` header as `Bearer <token>`.

### Register
- **POST** `/api/auth/register`
- **Body:**
  ```json
  {
    "name": "string",
    "email": "string",
    "password": "string"
  }
  ```
- **Response:**
  - 201 Created: `{ user, token }`
  - 400/409: Error message

### Login
- **POST** `/api/auth/login`
- **Body:**
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- **Response:**
  - 200 OK: `{ user, token }`
  - 401: Invalid credentials

---

## User Management

### Get Current User
- **GET** `/api/auth/me`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  - 200 OK: `{ user }`
  - 401: Unauthorized

---

## Asset Management

### Get All Assets
- **GET** `/api/assets`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  - 200 OK: `[ { asset }, ... ]`

### Get Asset by ID
- **GET** `/api/assets/:id`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  - 200 OK: `{ asset }`
  - 404: Not found

### Create Asset
- **POST** `/api/assets`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
  ```json
  {
    "title": "string",
    "description": "string",
    "file": "<file>" // multipart/form-data
  }
  ```
- **Response:**
  - 201 Created: `{ asset }`
  - 400: Validation error

### Update Asset
- **PUT** `/api/assets/:id`
- **Headers:** `Authorization: Bearer <token>`
- **Body:**
  ```json
  {
    "title": "string",
    "description": "string"
  }
  ```
- **Response:**
  - 200 OK: `{ asset }`
  - 404: Not found

### Delete Asset
- **DELETE** `/api/assets/:id`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  - 200 OK: `{ message: "Deleted" }`
  - 404: Not found

---

## OTP Services

### Send OTP
- **POST** `/api/auth/send-otp`
- **Body:**
  ```json
  {
    "email": "string"
  }
  ```
- **Response:**
  - 200 OK: `{ message: "OTP sent" }`
  - 400: Error message

### Verify OTP
- **POST** `/api/auth/verify-otp`
- **Body:**
  ```json
  {
    "email": "string",
    "otp": "string"
  }
  ```
- **Response:**
  - 200 OK: `{ message: "Verified" }`
  - 400: Error message

---

## File Uploads

- File uploads (e.g., for assets) use `multipart/form-data`.
- The field name for the file is typically `file`.
- Cloudinary is used for file storage; the response will include the file URL.

---

## General Flow

1. **User Registration/Login:**
   - Register or login to receive a JWT token.
2. **Authentication:**
   - Use the token in the `Authorization` header for all protected routes.
3. **OTP Verification:**
   - For actions requiring email verification, use the OTP endpoints.
4. **Asset Management:**
   - Create, read, update, and delete assets using the asset endpoints.
   - File uploads are handled via `multipart/form-data` and stored in Cloudinary.

---

## Error Handling

- All errors are returned as JSON with an `error` or `message` field.
- Common HTTP status codes: 200, 201, 400, 401, 404, 409.

---

## Environment Variables

- `.env` file is required with the following keys:
  - `PORT`
  - `MONGO_URI`
  - `JWT_SECRET`
  - `CLOUDINARY_CLOUD_NAME`
  - `CLOUDINARY_API_KEY`
  - `CLOUDINARY_API_SECRET`
  - `EMAIL_USER`
  - `EMAIL_PASS`

---

## Contact
For further questions, contact the backend team or check the codebase for more details.
