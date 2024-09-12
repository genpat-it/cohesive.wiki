Consider the following example for modeling visibility:

# Sources
- **`G1`**: Default source, already present in the system. This source should always be present when operating within COHESIVE, as it is crucial for ensuring the system functions correctly.
- **`HUMAN_HEALTH_WEB_SERVICE`**: Source for human health-related data.
- **`PUBLIC_HEALTH_WEB_SERVICE`**: Source for bacterial-related data.
- **`ENVIRONMENTAL_WEB_SERVICE`**: Source for environmental-related data.

# Applicants and Sources
1. **Main Applicant**: `ONE_HEALTH`
   - **Source**: `G1`

2. **Sub-applicants** (Child Applicants of `ONE_HEALTH`):
   - `HUMAN_HEALTH`
     - **Parent**: `ONE_HEALTH`
     - **Sources**: `G1`, `HUMAN_HEALTH_WEB_SERVICE`
   - `PUBLIC_HEALTH`
     - **Parent**: `ONE_HEALTH`
     - **Sources**: `G1`, `PUBLIC_HEALTH_WEB_SERVICE`
   - `ENVIRONMENTAL_HEALTH`
     - **Parent**: `ONE_HEALTH`
     - **Sources**: `G1`, `ENVIRONMENTAL_WEB_SERVICE`

# Groups
- `ONE_HEALTH_MANAGERS`
- `HUMAN_HEALTH_MANAGERS`
- `ANIMAL_HEALTH_MANAGERS`
- `ENVIRONMENTAL_HEALTH_MANAGERS`
- `HUMAN_HEALTH_BACTERIA_LAB` (Includes a filter by `Bacteria` species)
- `HUMAN_HEALTH_VIRUSES_LAB` (Includes a filter by `Viruses` species)
- `ANIMAL_HEALTH_BACTERIA_LAB` (Includes a filter by `Bacteria` species)
- `ANIMAL_HEALTH_VIRUSES_LAB` (Includes a filter by `Viruses` species)
- `ENVIRONMENTAL_HEALTH_BACTERIA_LAB` (Includes a filter by `Bacteria` species)
- `ENVIRONMENTAL_HEALTH_VIRUSES_LAB` (Includes a filter by `Viruses` species)

# Roles
- A group with a filter by `Bacteria` species
- A group with a filter by `Viruses` species

## Groups and Roles
In the visibility model, groups are used to organize users based on their responsibilities and access needs. However, some groups have additional filters applied to further limit their access to specific data. These filters act as roles within the group, which restrict the group’s visibility to particular species, data types, or workflows.

In this context, we can describe these filtered groups as "Group + Role". For example:

`HUMAN_HEALTH_BACTERIA_LAB` is a combination of the `HUMAN_HEALTH` group with the Bacteria role. This group has a filter applied to limit its visibility to bacterial data within human health-related workflows.
Similarly, HUMAN_HEALTH_VIRUSES_LAB represents a `HUMAN_HEALTHv group with a Viruses role, limiting visibility to viral data.

### Example Terminology:
- Group: Defines the broader set of permissions and responsibilities (e.g., `HUMAN_HEALTH`).
- Role: Adds a filter to restrict the group’s access to specific data (e.g., a filter for the Bacteria species or specific workflows).
So, for any group with a filter, it’s referred to as Group + Role. This structure allows more granular control of data visibility, ensuring users can only access the species, analyses, and workflows relevant to their role within a broader group.

# Users
- **Alice** (Assigned to the `ONE_HEALTH_MANAGERS` group)
- **Bob** (Assigned to the `ONE_HEALTH_MANAGERS` group)
- **Charlie** (Assigned to the `HUMAN_HEALTH_BACTERIA_LAB` group)
- **Diana** (Assigned to the `HUMAN_HEALTH_VIRUSES_LAB` group)
- **Eve** (Assigned to the `ANIMAL_HEALTH_BACTERIA_LAB` group)
- **Frank** (Assigned to the `ANIMAL_HEALTH_VIRUSES_LAB` group)
- **Grace** (Assigned to the `ENVIRONMENTAL_HEALTH_BACTERIA_LAB` group)
- **Hannah** (Assigned to the `ENVIRONMENTAL_HEALTH_VIRUSES_LAB` group)
- **Ivy** (Assigned to the `HUMAN_HEALTH_MANAGERS` group)
- **Jack** (Assigned to the `ANIMAL_HEALTH_MANAGERS` group)
- **Karen** (Assigned to the `ENVIRONMENTAL_HEALTH_MANAGERS` group)

# Group Associations to Applicants
- `ONE_HEALTH_MANAGERS` → `ONE_HEALTH`
- `HUMAN_HEALTH_BACTERIA_LAB` → `HUMAN_HEALTH`
- `HUMAN_HEALTH_VIRUSES_LAB` → `HUMAN_HEALTH`
- `ANIMAL_HEALTH_BACTERIA_LAB` → `PUBLIC_HEALTH`
- `ANIMAL_HEALTH_VIRUSES_LAB` → `PUBLIC_HEALTH`
- `ENVIRONMENTAL_HEALTH_BACTERIA_LAB` → `ENVIRONMENTAL_HEALTH`
- `ENVIRONMENTAL_HEALTH_VIRUSES_LAB` → `ENVIRONMENTAL_HEALTH`

# Visibility Slices

**Note**: By visibility, we refer to the visibility of **samples**, **species**, **analyses**, and other related data specific to the user's assigned groups and permissions.

1. **(`ONE_HEALTH`, `ONE_HEALTH_MANAGERS`, `G1`)**
   - Users: **Alice**, **Bob**
   - **Visibility**: Complete visibility across all sub-applicants and sources. Managers have access to all data and analyses regardless of source or species.

2. **(`HUMAN_HEALTH`, `HUMAN_HEALTH_BACTERIA_LAB`, `G1`)**
   - User: **Charlie**
   - **Visibility**: Charlie can view and analyze data related to human health with a focus on bacterial samples using the `G1` source.

3. **(`HUMAN_HEALTH`, `HUMAN_HEALTH_BACTERIA_LAB`, `HUMAN_HEALTH_WEB_SERVICE`)**
   - User: **Charlie**
   - **Visibility**: Charlie can also view and analyze bacterial samples related to human health using the `HUMAN_HEALTH_WEB_SERVICE` source.

4. **(`HUMAN_HEALTH`, `HUMAN_HEALTH_VIRUSES_LAB`, `G1`)**
   - User: **Diana**
   - **Visibility**: Diana can view and analyze data related to human health with a focus on viral samples using the `G1` source.

5. **(`HUMAN_HEALTH`, `HUMAN_HEALTH_VIRUSES_LAB`, `HUMAN_HEALTH_WEB_SERVICE`)**
   - User: **Diana**
   - **Visibility**: Diana can also view and analyze viral samples related to human health using the `HUMAN_HEALTH_WEB_SERVICE` source.

6. **(`PUBLIC_HEALTH`, `ANIMAL_HEALTH_BACTERIA_LAB`, `G1`)**
   - User: **Eve**
   - **Visibility**: Eve can view and analyze data related to bacterial samples with a focus on animal health using the `G1` source.

7. **(`PUBLIC_HEALTH`, `ANIMAL_HEALTH_BACTERIA_LAB`, `PUBLIC_HEALTH_WEB_SERVICE`)**
   - User: **Eve**
   - **Visibility**: Eve can also view and analyze bacterial samples related to animal health using the `PUBLIC_HEALTH_WEB_SERVICE` source.

8. **(`PUBLIC_HEALTH`, `ANIMAL_HEALTH_VIRUSES_LAB`, `G1`)**
   - User: **Frank**
   - **Visibility**: Frank can view and analyze data related to viral samples with a focus on animal health using the `G1` source.

9. **(`PUBLIC_HEALTH`, `ANIMAL_HEALTH_VIRUSES_LAB`, `PUBLIC_HEALTH_WEB_SERVICE`)**
   - User: **Frank**
   - **Visibility**: Frank can also view and analyze viral samples related to animal health using the `PUBLIC_HEALTH_WEB_SERVICE` source.

10. **(`ENVIRONMENTAL_HEALTH`, `ENVIRONMENTAL_HEALTH_BACTERIA_LAB`, `G1`)**
    - User: **Grace**
    - **Visibility**: Grace can view and analyze data related to environmental samples with a focus on bacterial data using the `G1` source.

11. **(`ENVIRONMENTAL_HEALTH`, `ENVIRONMENTAL_HEALTH_BACTERIA_LAB`, `ENVIRONMENTAL_WEB_SERVICE`)**
    - User: **Grace**
    - **Visibility**: Grace can also view and analyze environmental bacterial samples using the `ENVIRONMENTAL_WEB_SERVICE` source.

12. **(`ENVIRONMENTAL_HEALTH`, `ENVIRONMENTAL_HEALTH_VIRUSES_LAB`, `G1`)**
    - User: **Hannah**
    - **Visibility**: Hannah can view and analyze data related to environmental samples with a focus on viral data using the `G1` source.

13. **(`ENVIRONMENTAL_HEALTH`, `ENVIRONMENTAL_HEALTH_VIRUSES_LAB`, `ENVIRONMENTAL_WEB_SERVICE`)**
    - User: **Hannah**
    - **Visibility**: Hannah can also view and analyze environmental viral samples using the `ENVIRONMENTAL_WEB_SERVICE` source.

14. **(`HUMAN_HEALTH`, `HUMAN_HEALTH_MANAGERS`, `G1`)**
    - User: **Ivy**
    - **Visibility**: Ivy can view and manage data and analyses related to all sources and species within `HUMAN_HEALTH`.

15. **(`PUBLIC_HEALTH`, `ANIMAL_HEALTH_MANAGERS`, `G1`)**
    - User: **Jack**
    - **Visibility**: Jack can view and manage data and analyses related to all sources and species within `PUBLIC_HEALTH`.

16. **(`ENVIRONMENTAL_HEALTH`, `ENVIRONMENTAL_HEALTH_MANAGERS`, `G1`)**
    - User: **Karen**
    - **Visibility**: Karen can view and manage data and analyses related to all sources and species within `ENVIRONMENTAL_HEALTH`.

# Visibility Summary
- **Managers** (`Alice`, `Bob`, `Ivy`, `Jack`, and `Karen`) have complete visibility across all sub-applicants and sources within their respective areas of responsibility.
- **Charlie** has visibility on human health-related bacterial samples from both `G1` and `HUMAN_HEALTH_WEB_SERVICE` sources within `HUMAN_HEALTH`.
- **Diana** has visibility on human health-related viral samples from both `G1` and `HUMAN_HEALTH_WEB_SERVICE` sources within `HUMAN_HEALTH`.
- **Eve** has visibility on animal health-related bacterial samples from both `G1` and `PUBLIC_HEALTH_WEB_SERVICE` sources within `PUBLIC_HEALTH`.
- **Frank** has visibility on animal health-related viral samples from both `G1` and `PUBLIC_HEALTH_WEB_SERVICE` sources within `PUBLIC_HEALTH`.
- **Grace** has visibility on environmental bacterial samples from both `G1` and `ENVIRONMENTAL_WEB_SERVICE` sources within `ENVIRONMENTAL_HEALTH`.
- **Hannah** has visibility on environmental viral samples from both `G1` and `ENVIRONMENTAL_WEB_SERVICE` sources within `ENVIRONMENTAL_HEALTH`.

This visibility model ensures that users can access and analyze only the data pertinent to their roles and permissions, providing a tailored view of the data according to their specific needs and assigned groups.

# Final Diagram

This will be the final visibility model we aim to achieve by the end of this section, "Organizational Setup."

```
ONE_HEALTH
│   ├── Sources: G1
│
├── Groups:
│   └── ONE_HEALTH_MANAGERS
│       └── Users: Alice, Bob
│
├── HUMAN_HEALTH
│   ├── Sources: G1, HUMAN_HEALTH_WEB_SERVICE
│   └── Groups + Roles:
│       ├── HUMAN_HEALTH_BACTERIA_LAB (Role: Bacteria)
│       │   └── Users: Charlie
│       ├── HUMAN_HEALTH_VIRUSES_LAB (Role: Viruses)
│       │   └── Users: Diana
│       └── HUMAN_HEALTH_MANAGERS
│           └── Users: Ivy
│
├── PUBLIC_HEALTH
│   ├── Sources: G1, PUBLIC_HEALTH_WEB_SERVICE
│   └── Groups + Roles:
│       ├── ANIMAL_HEALTH_BACTERIA_LAB (Role: Bacteria)
│       │   └── Users: Eve
│       ├── ANIMAL_HEALTH_VIRUSES_LAB (Role: Viruses)
│       │   └── Users: Frank
│       └── ANIMAL_HEALTH_MANAGERS
│           └── Users: Jack
│
└── ENVIRONMENTAL_HEALTH
    ├── Sources: G1, ENVIRONMENTAL_WEB_SERVICE
    └── Groups + Roles:
        ├── ENVIRONMENTAL_HEALTH_BACTERIA_LAB (Role: Bacteria)
        │   └── Users: Grace
        ├── ENVIRONMENTAL_HEALTH_VIRUSES_LAB (Role: Viruses)
        │   └── Users: Hannah
        └── ENVIRONMENTAL_HEALTH_MANAGERS
            └── Users: Karen
```