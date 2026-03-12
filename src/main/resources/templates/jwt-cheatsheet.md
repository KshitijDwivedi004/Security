# JWT Spring Boot Internal Flow Cheat Sheet

---

## The Request Chain 🔗

```
REQUEST
   │
   ▼
JwtAuthFilter
   │  extracts token → calls JwtUtil.extractUsername(token)
   │  gets username  → calls UserDetailsService.loadUserByUsername()
   │  gets UserDetails → calls JwtUtil.isTokenValid(token, userDetails)
   │  if valid → sets SecurityContextHolder
   ▼
SecurityConfig (role check)
   │
   ▼
Controller
```

---

## Login Chain 🔗

```
AuthController.login(username, password)
   │
   ▼
AuthenticationManager.authenticate(UsernamePasswordAuthenticationToken)
   │  internally calls ↓
   ▼
UserDetailsService.loadUserByUsername(username)
   │  returns ↓
   ▼
UserDetails (username, password, authorities)
   │  AuthenticationManager BCrypt checks password against UserDetails.password
   │  if match → Authentication object returned
   ▼
JwtUtil.generateToken(UserDetails)
   │  returns ↓
   ▼
JWT String → sent to client
```

---

## What Returns What 📦

```
loadUserByUsername(username)       →  UserDetails
authenticate(authToken)            →  Authentication  (or throws exception)
generateToken(userDetails)         →  String (JWT)
extractUsername(token)             →  String (username)
isTokenValid(token, userDetails)   →  boolean
```

---

## Memory Trick 🧠

```
U  →  UsernamePasswordAuthenticationToken   (wraps credentials)
A  →  AuthenticationManager                 (validates them)
D  →  UserDetailsService                    (loads user from DB)
J  →  JwtUtil                               (generates/validates token)
S  →  SecurityContextHolder                 (stores who is logged in)
```

> **"You (U) Ask (A) the Database (D) for a JWT (J) and Store it (S)"**

---

## What Each Class OWNS 🏠

| Class | Owns | Returns |
|---|---|---|
| `JwtAuthFilter` | Intercepts every request | Nothing — sets context |
| `JwtUtil` | Token logic | `String` / `boolean` / `Claims` |
| `AuthenticationManager` | Validates credentials | `Authentication` or `Exception` |
| `UserDetailsService` | Fetches user from DB | `UserDetails` |
| `SecurityContextHolder` | Stores current user | `Authentication` |
| `SecurityConfig` | Defines URL + role rules | `SecurityFilterChain` |

---

## The 2 Scenarios Side by Side

```
LOGIN FLOW                          REQUEST FLOW
────────────────────────────────    ────────────────────────────────
Client sends credentials            Client sends JWT token
         │                                     │
AuthenticationManager                    JwtAuthFilter
         │                                     │
UserDetailsService (load)           JwtUtil.extractUsername
         │                                     │
BCrypt password check               UserDetailsService (load)
         │                                     │
JwtUtil.generateToken               JwtUtil.isTokenValid
         │                                     │
Return JWT String                   SecurityContextHolder.set
                                               │
                                         Role check (config)
                                               │
                                           Controller
```

---

## Fail Points ⚠️

```
authenticate()  fails   →  BadCredentialsException  →  401 Unauthorized
isTokenValid()  false   →  SecurityContext NOT set   →  401 Unauthorized
Role mismatch           →  AccessDeniedException     →  403 Forbidden
```

---

## Quick Reference Card 📌

```
TOKEN LIFECYCLE
───────────────────────────────────────────────────
Created   →  JwtUtil.generateToken(userDetails)
Sent      →  Authorization: Bearer <token>
Parsed    →  JwtUtil.extractUsername(token)
Validated →  JwtUtil.isTokenValid(token, userDetails)
Stored    →  SecurityContextHolder.getContext().setAuthentication()
Expires   →  jwt.expiration in application.properties
```

```
WRISTBAND MENTAL MODEL
───────────────────────────────────────────────────
Login     =  Show ID at reception → get wristband (token)
Request   =  Show wristband at door (JwtAuthFilter)
Role      =  Wristband color → ADMIN 🔴  or  USER 🟡
Expiry    =  Wristband expires at midnight (jwt.expiration)

No wristband   →  401
Wrong color    →  403
Valid          →  ✅ Access granted
```
