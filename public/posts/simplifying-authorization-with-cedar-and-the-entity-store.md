---
slug: simplifying-authorization-with-cedar-and-the-entity-store
title: Simplifying Authorization with Cedar and the Entity Store
description: Explore Cedar, AWS's open-source policy engine. Learn how the Entity Store enables fine-grained, relationship-based authorization without messy code.
author: Vijay Thirugnanam
coverImage: ""
type: kb
createdTime: 2026-08-13T04:11:00.219Z
updatedTime: 2026-08-13T04:11:00.219Z
chatId: b2eda1a1-5366-41f5-beba-54dcf67e1f76
redirects: []
---
Modern software applications are growing increasingly complex, and with that complexity comes a headache for developers: authorization. We often find ourselves burying rules inside our application logic, creating tangled messes of `if/else` statements that are hard to test, harder to maintain, and nearly impossible to audit.

This is where a policy engine like **Cedar** comes in.

In this post, we’ll explore what Cedar is, how it works, and the critical role of the Entity Store in making fine-grained authorization possible.

## What is Cedar?

At its core, Cedar is a "decision-making brain" for your application. It is an open-source policy engine developed by AWS designed to answer a single question: **"Is User X allowed to do Action Y on Resource Z?"**

Instead of your business logic checking permissions, you delegate that task to Cedar. This separation of concerns allows you to modify security rules without touching a single line of your application code.

### The Bouncer Analogy

The easiest way to visualize Cedar is to think of a nightclub.
*   **The Application** is the bartender mixing drinks.
*   **The User** is the patron trying to get into the VIP section.
*   **The Cedar Engine** is the bouncer standing at the velvet rope.

The bartender doesn't stop making drinks to check IDs. Instead, they just ask the bouncer, "Can this person go in?" The bouncer checks their rulebook (policies) and the guest list (data) and signals "Yes" or "No."

## How Cedar Works: The Core Model

To make a decision, Cedar requires a query containing four specific data points:

1.  **Principal:** Who is making the request? (e.g., `User::"Alice"`).
2.  **Action:** What are they trying to do? (e.g., `Action::"delete"`).
3.  **Resource:** What is the target? (e.g., `File::"document.pdf"`).
4.  **Context:** The environment or circumstance (e.g., is it business hours? What is the IP address?).

### Why Cedar is Different

Traditional access control often uses Role-Based Access Control (RBAC), which is coarse-grained. For example: "All *Editors* can *Delete* *Articles*."

Cedar allows for **fine-grained** and **relationship-based** authorization. For instance: *"Alice can delete this specific photo only if she is the author of the photo OR she is a member of the 'Admin' group that owns the photo."*

Cedar policies are written in a readable, Rust-like language. Here is an example of a simple policy:

```cedar
permit(
    principal,
    action == Action::"view",
    resource
)
when {
    // Allow view access only if the principal belongs
    // to the same group that owns the resource.
    resource.owner == principal.group
};
```

### The "Verifier" Advantage

One of Cedar's standout features is the **Verifier**. Before you even deploy your policies to production, you can run the Verifier against your policy set and data schema. It acts like a static code analyzer, ensuring you haven't accidentally written conflicting rules, referenced non-existent attributes, or created logic that would allow unauthorized access.

## The Workflow: Who Supplies What?

A crucial aspect of understanding Cedar is realizing that the engine itself is stateless. It doesn't know who your users are or what your database looks like. **Your application code supplies everything.**

When a request comes into your backend (e.g., Alice clicks "Delete"), your code pauses and performs three steps:

1.  **Principal:** Your code extracts the User ID from the authentication token (JWT) and maps it to a Cedar Principal.
2.  **Resource:** Your code queries your database for the target object (the file) and maps it to a Cedar Resource.
3.  **Action:** Your code maps the API endpoint (e.g., `DELETE /files/{id}`) to a Cedar Action string (e.g., `Action::"delete"`).

Your code bundles these three elements into an *Authorization Request* and sends it to the Cedar engine. Cedar evaluates the request against your policies and returns `Allow` or `Deny`.

## Deep Dive: The Entity Store

So far, we have the Principal, Action, and Resource. But how does Cedar know if Alice is in the "Admin" group or if she is the "author" of the file?

This information comes from the **Entity Store**.

### What is the Entity Store?

Think of the Entity Store as the "World State" or the "Context" for your authorization engine. It is a collection of all the Users, Groups, Roles, and Resources (and their relationships) that Cedar might need to look up to make a decision.

While the Authorization Request says "Alice is trying to delete File X," the Entity Store provides the background info: "Alice has the role 'Manager', and File X belongs to Department 'Finance'."

### The Structure of the Entity Store

In Cedar, the Entity Store is a collection of **Entities**. Every entity in the store follows a strict structure, usually represented in JSON. Each entity has three main components:

1.  **`uid` (Unique Identifier):** The primary key. It must contain a Type (e.g., `User`, `Photo`) and an ID (e.g., `"alice"`).
2.  **`attrs` (Attributes):** A dictionary of key-value pairs describing the entity (e.g., `jobTitle: "Engineer"`).
3.  **`parents` (Parents):** A list of UIDs representing hierarchies. This is how you define relationships. If `Alice` has a parent of `Team::"Engineering"`, she is considered a member of that team.

#### A Concrete Example

Imagine we have a user named Alice, who belongs to the Engineering team. We also have a repository owned by that team.

**1. The Principal (Alice)**
```json
{
  "uid": { "type": "User", "id": "alice" },
  "attrs": {
    "jobTitle": "Engineer",
    "securityClearance": 3
  },
  "parents": [
    { "type": "Team", "id": "Engineering" } 
  ]
}
```
*Note the `parents` field: this links Alice to the Engineering group.*

**2. The Resource (The Repository)**
```json
{
  "uid": { "type": "Repository", "id": "backend-api" },
  "attrs": {
    "isPublic": false,
    "ownerId": "alice"
  },
  "parents": [
    { "type": "Team", "id": "Engineering" } 
  ]
}
```
*This repository also has the Engineering team as a parent, meaning the team owns it.*

**3. The Policy**
```cedar
permit(principal, action, resource)
when {
    // Rule: User must be in the same team as the repository
    resource in principal.parent
};
```

When evaluating the request, Cedar looks up Alice in the Entity Store, sees she is a child of "Engineering." It looks up the repository, sees it is a child of "Engineering." It compares the two, finds a match, and returns `Permit`.

## Conclusion

Cedar represents a shift toward treating authorization as a first-class citizen in software architecture. By externalizing logic into a dedicated engine and defining relationships via a structured Entity Store, developers can build applications that are secure, flexible, and easier to maintain.

The engine doesn't do the actual work of moving data or serving pages—it simply focuses on one thing: making fast, accurate, and verifiable decisions about who gets to do what.