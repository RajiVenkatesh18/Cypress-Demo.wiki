Welcome to the Cypress-Demo wiki!

| Status   | HTTP Method | Endpoint                                                                 |
|----------|-------------|--------------------------------------------------------------------------|
| ✅ PASS  | POST        | /v{number}/sm/clinician/cprswlc/cprs/notes                               |
| ✅ PASS  | GET         | /v{number}/sm/clinician/cprswlc/cprs/notespreview                        |
| ✅ PASS  | GET         | /v{number}/sm/clinician/cprswlc/worloadcredit/dssunits                   |
| ✅ PASS  | GET         | /v{number}/sm/clinician/cprswlc/worloadcredit/ecsprocedures              |
| ✅ PASS  | GET         | /v{number}/sm/clinician/cprswlc/worloadcredit/eligibilities              |
| ✅ PASS  | POST        | /v{number}/sm/clinician/cprswlc/worloadcredit/ecssave                    |
| ✅ PASS  | GET         | /v{number}/sm/clinician/cprswlc/worloadcredit/problems                   |
| ✅ PASS  | DELETE      | /v{number}/sm/clinician/messagemgmt/clinicians/triageMembers             |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/clinicians/preferences               |
| ✅ PASS  | POST        | /v{number}/sm/clinician/messagemgmt/clinicians/preferences               |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/clinicians/clincianinfo              |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/clinicians/cliniciansearch           |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/clinicians/clinician                 |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/clinicians/triagegroups              |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/clinicians/surrogateTriagegroups     |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/facilities                           |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/facilities/visnId                    |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/facilities//facilitybystation?stationNumber={} null |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/facilities/facilitybypatient?stationNumber={}&patientId={} |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/facilities/facilitiesblockedforPatient |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/facilities/facilitiesblocked?patientId={}&stationNumber={}|
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders                               |
| ✅ PASS  | DELETE      | /v{number}/sm/clinician/messagemgmt/folders/deletefolders                |
| ✅ PASS  | POST        | /v{number}/sm/clinician/messagemgmt/folders/messages                     |
| ✅ PASS  | POST        | /v{number}/sm/clinician/messagemgmt/folders/newfolders                   |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/remindercounts                 |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/todayremindercounts                 |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/escalatedcounts                |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/reassigncounts                 |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/completedcounts                 |
| ✅ PASS  | PUT         | /v{number}/sm/clinician/messagemgmt/folders/renamefolders                  |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/personalfolders                |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/subfolders                |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/folders/cprsalertscounts               |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/messages/basicmessage                |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/messages/messageinfo                 |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/messages/patientinfo                 |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/messages/reassignhistories           |
| ✅ PASS  | POST        | /v{number}/sm/clinician/messagemgmt/messages/messagereassignment         |
| ✅ PASS  | POST        | /v{number}/sm/clinician/messagemgmt/messages/messagesmove                |
| ✅ PASS  | PUT         | /v{number}/sm/clinician/messagemgmt/messages/assignmessages              |
| ✅ PASS  | PUT         | /v{number}/sm/clinician/messagemgmt/messages/assignmentstatus            |
| ✅ PASS  | DELETE      | /v{number}/sm/clinician/messagemgmt/messages/messagereminders            |
| ✅ PASS  | PUT         | /v{number}/sm/clinician/messagemgmt/messages/messagestatus               |
| ✅ PASS  | POST         | /v{number}/sm/clinician/messagemgmt/messages/reassign              |
| ✅ PASS  | PUT         | /v{number}/sm/clinician/messagemgmt/messages/assignmentstatus               |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/messages/viewmessages              |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/messages/treatmentFacilities         |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups                         |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups/patientfacilityblockedstatus |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups/triagegroup             |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups/triagegroupblocked      |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups/triagegroupblockedbysenderId |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups/triagegroupsforstation  |
| ✅ PASS  | GET         | /v{number}/sm/clinician/messagemgmt/triagegroups/triagegrpsbystation     |
| ✅ PASS  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/draft                   |
| ❌ FAIL  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/draft/attach            |
| ✅ PASS  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/reply                   |
| ✅ PASS  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/reply/draft             |
| ❌ FAIL  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/reply/draft/attach      |
| ❌ FAIL  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/reply/attach            |
| ✅ PASS  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/send                    |
| ❌ FAIL  | POST        | /v{number}/sm/clinician/sendmessage/sendmessages/send/attach             |
| ✅ PASS  | GET         | /v{number}/sm/clinician/surrogate/surrogates                             |
| ✅ PASS  | DELETE      | /v{number}/sm/clinician/surrogate/surrogates/deletesurrogate             |
| ✅ PASS  | GET         | /v{number}/sm/clinician/surrogate/surrogates/triagegroupsbystation       |
| ✅ PASS  | POST        | /v{number}/sm/clinician/surrogate/surrogates/surrogatefor                |
| ✅ PASS  | GET         | /v{number}/sm/clinician/surrogate/surrogates/usersurrogates              |







