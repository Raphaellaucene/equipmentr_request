# Spec: equipment replacement requests

Write short bullet points under each heading. You don't need to build anything.

## 1. What to build and why
A model-driven app to store and management employess, maybe js when necessery to make client business rules
(App type for store employees and for the other users, and why. Does it need anything pro-code?)

## 2. Data
(Dataverse tables, their main columns and how they relate.)
equipment (name, type, status, request(requestid), employee(system user or contact))
managers(name, isRegional(tue/false), Regional(regionalid))

## 3. The flow
(What starts it, the main steps, the approvals, and what happens when something fails.)
when the user sent request, need to select the manager ou conform area fill with the manage record related, after approve, change the status or iff has failure, status return to draft

## 4. Security
(Who sees and changes what, and how. How the flow signs in to the service desk API and where its secret lives.)
able audit in table and columns, we can use envirment variables to 

## 5. Settings per environment and release
(What changes between development, test and production, how you configure it, and how a new version gets to production.)

## 6. Acceptance criteria
(How we will know it works: at least three checks someone could run.)
