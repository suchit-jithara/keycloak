# KEYCLOAK SETUP INSTRUCTIONS 

STEP 1: Start Keycloak with Docker
-----------------------------------
docker run -p 8080:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
quay.io/keycloak/keycloak:latest start-dev


STEP 2: Configure Keycloak (http://localhost:8080)
--------------------------------------------------
1. Login with admin/admin
2. Create a new Realm: "demo-realm"
3. Create Roles:
    - Go to Realm Roles
    - Create role: "USER"
    - Create role: "ADMIN"

4. Create a Client:
    - Client ID: spring-boot-app
    - Client Protocol: openid-connect
    - Access Type: confidential
    - Valid Redirect URIs: http://localhost:8081/*
    - Web Origins: http://localhost:8081
    - Go to Credentials tab and copy the Client Secret
    - Update application.yml with this secret

5. Create Users:
   a) Regular User:
    - Username: john
    - Email: john@example.com
    - First Name: John
    - Last Name: Doe
    - Set Password (temporary: OFF)
    - Assign Role: USER

   b) Admin User:
    - Username: admin
    - Email: admin@example.com
    - First Name: Admin
    - Last Name: User
    - Set Password (temporary: OFF)
    - Assign Roles: USER, ADMIN


STEP 3: Testing the Application
--------------------------------

1. Start Spring Boot app on port 8081

2. Test Public Endpoint (No Auth):
   curl http://localhost:8081/api/public/hello

3. Test User Endpoint (Browser):
    - Open: http://localhost:8081/api/user/profile
    - Login with john / password
    - Should see user profile

4. Test Admin Endpoint:
    - Open: http://localhost:8081/api/admin/dashboard
    - Login with admin / password
    - Should see admin dashboard

5. Test with JWT Token (Postman/curl):

   a) Get Token:
   curl -X POST http://localhost:8080/realms/demo-realm/protocol/openid-connect/token \
   -H "Content-Type: application/x-www-form-urlencoded" \
   -d "client_id=spring-boot-app" \
   -d "client_secret=YOUR_CLIENT_SECRET" \
   -d "username=john" \
   -d "password=password" \
   -d "grant_type=password"

   b) Use Token:
   curl http://localhost:8081/api/user/dashboard \
   -H "Authorization: Bearer YOUR_ACCESS_TOKEN"


STEP 4: Important URLs
-----------------------
- Keycloak Admin: http://localhost:8080
- Spring Boot App: http://localhost:8081
- User Profile: http://localhost:8081/api/user/profile
- Admin Dashboard: http://localhost:8081/api/admin/dashboard
- Public Endpoint: http://localhost:8081/api/public/hello

*/
