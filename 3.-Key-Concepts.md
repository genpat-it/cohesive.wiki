# Applicants and Hierarchies

Applicants are entities (typically organizations) that request analyses. They can be structured hierarchically, allowing one applicant to be a parent of another. This hierarchy facilitates the representation of organizations with subdivisions, departments, or sub-organizations.

# Users, Groups, and Roles

Users can be organized into groups, each representing a set of users with similar roles or permissions within the system. In addition to groups, **roles** can further define user responsibilities and limit visibility. A role, often applied as a filter within a group, restricts access to specific species, analyses, or workflows.

For instance:
- A group might represent all users within a department, but their **role** could limit their access to only certain species (e.g., Bacteria or Viruses) or types of analyses.
- **Roles** can be considered as **specializations** within a group, defining what specific datasets or processes users can see or initiate.

# Associating Users, Groups, and Roles with Applicants

Users, when assigned to a group, can be linked to one or more applicants. This ensures users have access to the applicants they are responsible for. Similarly, if a group is associated with particular species, users in that group will have access to analyses or processes related to those species.

In combination with the **role**, this association further restricts access based on species, types of analyses, or workflows, making sure users can only access the data that is relevant to their defined role.

# Applicants and Sources

Each applicant is linked to a source, which helps track and manage the origins of data or analyses requested. If an applicant has multiple sources, you need to create separate pairs of (Applicant, Source) for each source. This ensures clear visibility and control over the sources used for each specific request.

**Important:** Ensure that at least one applicant is associated with the default source code G1. The G1 source is essential for utilizing the full range of system functionalities. Additional applicants can be associated with other sources as needed, but one applicant must always have the G1 source.

# User Profiles

A user profile is defined by a combination of the following three elements:
- **Applicant**: The entity requesting the analysis.
- **Source**: The origin of the data or analysis.
- **Group**: The user group to which the user belongs.
- **Role**: A further specialization that limits visibility or access to specific species, analyses, or workflows within the group.

In addition to the group, the **role** restricts the user’s profile to further define their responsibilities and data visibility. These restrictions may include access to specific species or the types of analyses that the user is authorized to initiate.

This approach allows fine-grained control over user access, ensuring that users only see or interact with the data that is relevant to their role in the organization.
