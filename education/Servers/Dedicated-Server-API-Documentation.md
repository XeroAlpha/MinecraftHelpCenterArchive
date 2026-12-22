---
title: Dedicated Server API Documentation
date: 2026-09-18T17:07:08Z
updated: 2026-12-22T19:08:13Z
categories: Servers
link: https://edusupport.minecraft.net/hc/en-us/articles/53703908318868-Dedicated-Server-API-Documentation
hash:
  h_01M9GRNPNXAKW9Q870HKS1GJT0: table-of-contents
  h_01M9GRNPNX65M52AQV7MPA2TWG: 1-overview
  h_01M9GRNPNXSRQW4CT90X9R43ME: 13-api-versions-and-authentication
  h_01M9GRNPNYE3JRM5MBT174KG8R: 11-how-to-find-your-tenant-id
  h_01M9GRNPNYWZYHRC83BNWBSRNC: 12-all-errors
  overview-all-errors-400: "400"
  h_01M9GRNPNYC1PFYYVK5Z3WAGS0: 400---cross-tenant-is-not-enabled-for-this-server
  h_01M9GRNPNY6H4YTKEZJ4CJSDGS: 400---cross-tenant-is-not-enabled-for-this-tenant
  h_01M9GRNPNYWJDNT0PT28V3VB4T: 400---invalid-tenantid-entered
  h_01M9GRNPNYSZEQ5VM40E7V9RR2: 400---ip-address-information-incomplete
  h_01M9GRNPNY2H7BBZRBFDT1HF4R: 400---request-was-malformed
  h_01M9GRNPNY79EMV12Z1DB2RQZF: 400---server-is-disabled-enable-server-before-use
  h_01M9GRNPNYDNYNBMX5NX3B31B0: 400---unable-to-decrypt-the-password
  h_01M9GRNPNY14KW8SAVDD37DPT6: 400---unsupported-transport-type
  overview-all-errors-401: "401"
  h_01M9GRNPNYH2G7HKN0A68CAPMB: 401---invalid-token
  overview-all-errors-403: "403"
  h_01M9GRNPNYRN5D42RN26XQC767: 403---dedicated-server-is-not-enabled-for-this-tenant
  h_01M9GRNPNYJN8F5QZTWKM2WZSS: 403---insufficient-partner-permissions
  h_01M9GRNPNYYEXT454KPYJEVQ4V: 403---missing-or-incorrect-password
  h_01M9GRNPNYKGEJT755CJHA0YB8: 403---must-be-server-owner-to-perform-request
  h_01M9GRNPNYVM7ZVBN57K4WERRR: 403---requires-admin-level-permissions
  h_01M9GRNPNYENT8X7JJKE9CTTCG: 403---server-is-not-available-in-your-tenant
  overview-all-errors-404: "404"
  h_01M9GRNPNYKEXZY3DBBVEWD1MF: 404---resources-not-found
  h_01M9GRNPNY5QV4Z23DAP3H36XN: 404---server-hosting-information-not-found-server-may-not-be-online
  h_01M9GRNPNZ16M0W58NTX160VKR: 404---server-invite-not-found
  h_01M9GRNPNZVSAKFTHTM58K60N0: 404---servers-not-found
  h_01M9GRNPNZHYAMDHKKF7VD76AA: 404---tenant-specific-server-information-not-found
  overview-all-errors-409: "409"
  h_01M9GRNPNZ3SPFSZCA7QPQPCWR: 409---invite-already-sent
  overview-all-errors-500: "500"
  h_01M9GRNPNZPD5S3HYM56D5NJP2: 500---internal-server-error
  h_01M9GRNPNZKKHD93PPQDTCRZXW: 2-client-endpoints
  h_01M9GRNPNZ86HPNNCCCN0BA9MB: 25-get-
  h_01M9GRNPNZW23QPRGQ5CP6XG8B: 21-post-
  client-endpoints-client-check_server_access-explanation: overview
  client-endpoints-client-check_server_access-examples: examples
  client-endpoints-client-check_server_access-errors: errors
  h_01M9GRNPNZ5FFP6MF60CMZT84X: 400---request-was-malformed-1
  h_01M9GRNPNZFPPQ2G83YESBRMH1: 401---invalid-token-1
  h_01M9GRNPNZHBJJ6Z2FKQASPW9N: 403---dedicated-server-is-not-enabled-for-this-tenant-1
  h_01M9GRNPNZK9DJ0944ESCRC566: 403---server-is-not-available-in-your-tenant-1
  h_01M9GRNPNZQEV8H1J7MDEE41JP: 404---servers-not-found-1
  h_01M9GRNPNZ8ZX7W2SXGCEEJTSK: 22-get-
  client-endpoints-client-fetch_broadcasted_servers-explanation: overview-1
  client-endpoints-client-fetch_broadcasted_servers-examples: examples-1
  client-endpoints-client-fetch_broadcasted_servers-errors: errors-1
  h_01M9GRNPP0FW0DRNW39047Q9G0: 400---request-was-malformed-2
  h_01M9GRNPP0TX8MB563VCN5M41P: 401---invalid-token-2
  h_01M9GRNPP0D6ASZYGA58WYDGN2: 403---dedicated-server-is-not-enabled-for-this-tenant-2
  h_01M9GRNPP0HH2WY58HYVZW55DH: 23-post-
  client-endpoints-client-fetch_server_info-explanation: overview-2
  client-endpoints-client-fetch_server_info-examples: examples-2
  client-endpoints-client-fetch_server_info-errors: errors-2
  h_01M9GRNPP043W0ZVHCZ2A3Y1RW: 400---request-was-malformed-3
  h_01M9GRNPP1HER40PKA2C5GDTTY: 401---invalid-token-3
  h_01M9GRNPP1AR4JH5XAV6WBKP6M: 404---resources-not-found-1
  h_01M9GRNPP187RG0T5PE3144M2A: 404---servers-not-found-2
  h_01M9GRNPP1G3FS0WXRE08RHSC4: 404---tenant-specific-server-information-not-found-1
  h_01M9GRNPP1RHP1XQ8JGEVHF6H6: 500---internal-server-error-1
  h_01M9GRNPP1TEDH7BYRBTN8HEYC: 24-post-
  client-endpoints-client-join_server-explanation: overview-3
  h_01M9GRNPP1XF2974MZY89E63FK: details
  client-endpoints-client-join_server-examples: examples-3
  client-endpoints-client-join_server-errors: errors-3
  h_01M9GRNPP1DTP8GZFA27FQTR4Y: 400---unable-to-decrypt-the-password-1
  h_01M9GRNPP15WPX09EAFCHTS6VW: 400---server-is-disabled-enable-server-before-use-1
  h_01M9GRNPP1G6T136PB808ADR37: 400---request-was-malformed-4
  h_01M9GRNPP2MZ2WZ0EBMXJW9AV0: 401---invalid-token-4
  h_01M9GRNPP20HHSR6JMNTEWYA8P: 403---missing-or-incorrect-password-1
  h_01M9GRNPP2D43TRG3MW1ZKJ1MM: 404---servers-not-found-3
  h_01M9GRNPP26G5V6K8R40ZQDYXM: 404---tenant-specific-server-information-not-found-2
  h_01M9GRNPP2CQ2P67JK89WQBKQ0: 404---server-hosting-information-not-found-server-may-not-be-online-1
  h_01M9GRNPP2V7QHZANEB9SJTHJE: 3-server-endpoints
  h_01M9GRNPP2VJQD3QFE81KF7FN2: 38-get-
  h_01M9GRNPP2HX6XRAD3R8MKD7CB: 39-get-
  h_01M9GRNPP2SYAS1MF62MC7BSJN: dedicated-server-api-endpoint-flow
  h_01M9GRNPP2QTT47G07C6C2YXCJ: 31-post-
  server-endpoints-server-dehost-explanation: overview-4
  server-endpoints-server-dehost-examples: examples-4
  server-endpoints-server-dehost-errors: errors-4
  h_01M9GRNPP28G792DGE1JRJ7Q6G: 400---request-was-malformed-5
  h_01M9GRNPP2C3B4C3T96C3XKWXP: 401---invalid-token-5
  h_01M9GRNPP334PDXWG59AVM84DH: 404---servers-not-found-4
  h_01M9GRNPP3AGYCXXPZEXJ03KQP: 32-get-
  server-endpoints-server-fetch_joiner_info-explanation: overview-5
  h_01M9GRNPP3Y28154T65ZHR665K: details-1
  server-endpoints-server-fetch_joiner_info-examples: examples-5
  server-endpoints-server-fetch_joiner_info-errors: errors-5
  h_01M9GRNPP37BCG2RRX0MK7R8P4: 400---request-was-malformed-6
  h_01M9GRNPP3NA7R402YD0XRQSZT: 401---invalid-token-6
  h_01M9GRNPP3JB9CRSVEPBYJG7AS: 404---server-hosting-information-not-found-server-may-not-be-online-2
  h_01M9GRNPP3A4CTWAAS71023A25: 33-get-
  server-endpoints-server-fetch_token-explanation: overview-6
  server-endpoints-server-fetch_token-examples: examples-6
  server-endpoints-server-fetch_token-errors: errors-6
  h_01M9GRNPP3GT45A1V3K47MJZ81: 400---request-was-malformed-7
  h_01M9GRNPP3CK57WBEQ4NRNR0KW: 401---invalid-token-7
  h_01M9GRNPP3JY2JZ0DHFS0D66CB: 403---dedicated-server-is-not-enabled-for-this-tenant-3
  h_01M9GRNPP3PERBR37EBNTX0ZNR: 403---server-is-not-available-in-your-tenant-2
  h_01M9GRNPP49GTNPGR7EG0BVCMP: 404---servers-not-found-5
  h_01M9GRNPP4E07EGWYJYCD9CAE2: 34-post-
  server-endpoints-server-host-explanation: overview-7
  server-endpoints-server-host-examples: examples-7
  server-endpoints-server-host-errors: errors-7
  h_01M9GRNPP4DHPHP9KH6BY0GKG8: 400---unsupported-transport-type-1
  h_01M9GRNPP4QZKD8JR89394XMXW: 400---ip-address-information-incomplete-1
  h_01M9GRNPP41FWEDGK7R60NKK55: 400---request-was-malformed-8
  h_01M9GRNPP43ZQ7WNGW64Y9571Q: 401---invalid-token-8
  h_01M9GRNPP4779A0F4M6GRY03SS: 404---servers-not-found-6
  h_01M9GRNPP4RWNYJ10XJR3Y4QPP: 35-post-
  server-endpoints-server-refresh_token-explanation: overview-8
  server-endpoints-server-refresh_token-examples: examples-8
  server-endpoints-server-refresh_token-errors: errors-8
  h_01M9GRNPP4PQEPNHKJ5N6W0HRY: 400---request-was-malformed-9
  h_01M9GRNPP4QDP6F7TVBS63S37B: 401---invalid-token-9
  h_01M9GRNPP4GERW0WGZ8YX9QGTK: 36-post-
  server-endpoints-server-register-explanation: overview-9
  server-endpoints-server-register-examples: examples-9
  server-endpoints-server-register-errors: errors-9
  h_01M9GRNPP5TQDEH0ZGR131ART2: 400---request-was-malformed-10
  h_01M9GRNPP5E2NV1160G9NV85GF: 401---invalid-token-10
  h_01M9GRNPP5MJVQ5SRZHHEG07DY: 403---dedicated-server-is-not-enabled-for-this-tenant-4
  h_01M9GRNPP5N6JPHN6Z05Q9RGP0: 37-post-
  server-endpoints-server-update-explanation: overview-10
  server-endpoints-server-update-examples: examples-10
  server-endpoints-server-update-errors: errors-10
  h_01M9GRNPP5P2CX603KSFXZCPDB: 400---request-was-malformed-11
  h_01M9GRNPP57270CK6KKBQ16YV3: 401---invalid-token-11
  h_01M9GRNPP5A8N6D3R38Y3QKXZG: 404---servers-not-found-7
  h_01M9GRNPP55AFR650CH3QMTTXQ: 4-tooling-endpoints
  h_01M9GRNPP59DKRQF9YAYBDJAT8: 410-post-
  h_01M9GRNPP5B1AVVEXZ94WY0PNZ: 41-post-
  tooling-endpoints-tooling-accept_server_invite-explanation: overview-11
  tooling-endpoints-tooling-accept_server_invite-examples: examples-11
  tooling-endpoints-tooling-accept_server_invite-errors: errors-11
  h_01M9GRNPP6RCT9BXVQFHDZ191A: 400---invalid-tenantid-entered-1
  h_01M9GRNPP6AX0WGC7FHKXSKTJA: 400---request-was-malformed-12
  h_01M9GRNPP6SCNV0D0AJJ2Q37A6: 400---cross-tenant-is-not-enabled-for-this-server-1
  h_01M9GRNPP6C17JTF338GRF99HH: 400---cross-tenant-is-not-enabled-for-this-tenant-1
  h_01M9GRNPP62PWPF7XH67DK0CCG: 401---invalid-token-12
  h_01M9GRNPP6E5F5ZQFQFPY9RQJ1: 403---must-be-server-owner-to-perform-request-1
  h_01M9GRNPP6SB2ER15SMPJV7JK0: 403---requires-admin-level-permissions-1
  h_01M9GRNPP6P8QN3BN38V04K5MG: 403---insufficient-partner-permissions-1
  h_01M9GRNPP65ET3ZR7N7C9ZSHF6: 404---server-invite-not-found-1
  h_01M9GRNPP6A86P6T9J029VSKQN: 404---servers-not-found-8
  h_01M9GRNPP6XKD1G09K9820FSQ2: 42-post-
  tooling-endpoints-tooling-create_server_invite-explanation: overview-12
  tooling-endpoints-tooling-create_server_invite-examples: examples-12
  tooling-endpoints-tooling-create_server_invite-errors: errors-12
  h_01M9GRNPP614E3FPP6NWJ1XV8F: 400---invalid-tenantid-entered-2
  h_01M9GRNPP68V8RRPD55Q29BVXH: 400---request-was-malformed-13
  h_01M9GRNPP62MY2835WAGWXMV6V: 400---cross-tenant-is-not-enabled-for-this-tenant-2
  h_01M9GRNPP7Y66HTSRR1R4QEERT: 401---invalid-token-13
  h_01M9GRNPP7CRRG17EP76J95PEM: 403---requires-admin-level-permissions-2
  h_01M9GRNPP7W6P8VGE0H3GXFBYE: 403---insufficient-partner-permissions-2
  h_01M9GRNPP7C77Z9ZCGRVV4324K: 404---servers-not-found-9
  h_01M9GRNPP705SZB0MYQQGNXW8F: 409---invite-already-sent-1
  h_01M9GRNPP7T160J13YHB1WMN61: 43-post-
  tooling-endpoints-tooling-delete_server_registration-explanation: overview-13
  tooling-endpoints-tooling-delete_server_registration-examples: examples-13
  tooling-endpoints-tooling-delete_server_registration-errors: errors-13
  h_01M9GRNPP7ZAS6QPK3FS5N57KS: 400---invalid-tenantid-entered-3
  h_01M9GRNPP7YEBBPVSX8WWV8D6V: 400---request-was-malformed-14
  h_01M9GRNPP7QMDKPMC4QX16TGMJ: 401---invalid-token-14
  h_01M9GRNPP73T8NQZE0EVHH5QF3: 403---requires-admin-level-permissions-3
  h_01M9GRNPP7B1ET5AWKX15ZVMH1: 500---internal-server-error-2
  h_01M9GRNPP7CZGFP61E9P9T2J53: 44-post-
  tooling-endpoints-tooling-edit_server_info-explanation: overview-14
  tooling-endpoints-tooling-edit_server_info-examples: examples-14
  tooling-endpoints-tooling-edit_server_info-errors: errors-14
  h_01M9GRNPP8WDRW6DDEE29J7FBH: 400---unable-to-decrypt-the-password-2
  h_01M9GRNPP8E5BPTWB1HT9BKD52: 400---invalid-tenantid-entered-4
  h_01M9GRNPP8DRQGENBXMN6PP6WC: 400---request-was-malformed-15
  h_01M9GRNPP8DZVZ5KRY3J0NVH80: 401---invalid-token-15
  h_01M9GRNPP8Z3JPB5HF8QN72AWF: 403---requires-admin-level-permissions-4
  h_01M9GRNPP8JX3PMPZ3D2TNHXBH: 403---insufficient-partner-permissions-3
  h_01M9GRNPP8HD6FQWVR6FP264X6: 404---servers-not-found-10
  h_01M9GRNPP8CXQDVCD7WJYNSVXT: 404---tenant-specific-server-information-not-found-3
  h_01M9GRNPP81GG765WXBXT9RY38: 45-post-
  tooling-endpoints-tooling-edit_tenant_settings-explanation: overview-15
  tooling-endpoints-tooling-edit_tenant_settings-examples: examples-15
  tooling-endpoints-tooling-edit_tenant_settings-errors: errors-15
  h_01M9GRNPP94AT1BATBJX5P1F9V: 400---invalid-tenantid-entered-5
  h_01M9GRNPP90E563QVKTVBBEYNC: 400---request-was-malformed-16
  h_01M9GRNPP9DY4BT5YK55PGZDX6: 401---invalid-token-16
  h_01M9GRNPP9YFCK4096NKNCCCHC: 403---requires-admin-level-permissions-5
  h_01M9GRNPP9NJNZBJD4X3HMFV4S: 403---insufficient-partner-permissions-4
  h_01M9GRNPP97A8KPFPHNA8B6RPP: 46-get-
  tooling-endpoints-tooling-fetch_all_server_ids-explanation: overview-16
  tooling-endpoints-tooling-fetch_all_server_ids-examples: examples-16
  tooling-endpoints-tooling-fetch_all_server_ids-errors: errors-16
  h_01M9GRNPP94VPQE7A3EXA4GV50: 400---request-was-malformed-17
  h_01M9GRNPP9PX3HGFKH74EWQE0A: 401---invalid-token-17
  h_01M9GRNPP99279GCMGKPKVCX0C: 403---requires-admin-level-permissions-6
  h_01M9GRNPP9T5CQNC1B879ZYV4R: 47-post-
  tooling-endpoints-tooling-fetch_server_info-explanation: overview-17
  tooling-endpoints-tooling-fetch_server_info-examples: examples-17
  tooling-endpoints-tooling-fetch_server_info-errors: errors-17
  h_01M9GRNPPAXAGGXVPFAT7HXF1M: 400---invalid-tenantid-entered-6
  h_01M9GRNPPAPF0N7AQEDH8EDTWB: 400---request-was-malformed-18
  h_01M9GRNPPAQG50CA2J9J2BX8AQ: 401---invalid-token-18
  h_01M9GRNPPA90R6H49Q5BE5NZ5C: 403---requires-admin-level-permissions-7
  h_01M9GRNPPAJ1KF53SVQW7Q6T1B: 403---insufficient-partner-permissions-5
  h_01M9GRNPPAY17QRVNHS2PBZPA2: 403---must-be-server-owner-to-perform-request-2
  h_01M9GRNPPA0YATTNZQFBB0BTB0: 404---resources-not-found-2
  h_01M9GRNPPA5805E488T1F91KK2: 404---servers-not-found-11
  h_01M9GRNPPAC2Y7TAKCCDRT8MYA: 404---tenant-specific-server-information-not-found-4
  h_01M9GRNPPA1E6NACW7YHHE1XAB: 48-get-
  tooling-endpoints-tooling-fetch_tenant_settings-explanation: overview-18
  tooling-endpoints-tooling-fetch_tenant_settings-examples: examples-18
  tooling-endpoints-tooling-fetch_tenant_settings-errors: errors-18
  h_01M9GRNPPB9X1HW24CT0AZZ9E5: 400---invalid-tenantid-entered-7
  h_01M9GRNPPB20SAJSTTVK4P4TF2: 400---request-was-malformed-19
  h_01M9GRNPPBYXC423JJPXB77GS5: 401---invalid-token-19
  h_01M9GRNPPB115MGFESNFB3FQHZ: 403---requires-admin-level-permissions-8
  h_01M9GRNPPBQQWKD51MV1PEMZ5C: 403---insufficient-partner-permissions-6
  h_01M9GRNPPB94AFYJCXCD80YYST: 49-post-
  tooling-endpoints-tooling-remove_server_connection-explanation: overview-19
  tooling-endpoints-tooling-remove_server_connection-examples: examples-19
  tooling-endpoints-tooling-remove_server_connection-errors: errors-19
  h_01M9GRNPPBN1SFKV4Z9B5P8R3P: 400---invalid-tenantid-entered-8
  h_01M9GRNPPBTCAZJCR1NAFM99Y8: 400---request-was-malformed-20
  h_01M9GRNPPB79HWRWDY5R2X867E: 401---invalid-token-20
  h_01M9GRNPPB6ARSYB4BJ73HYEME: 403---requires-admin-level-permissions-9
  h_01M9GRNPPB472DVQ2FVJKX9Z93: 404---resources-not-found-3
  h_01M9GRNPPBQWBCATN1NN95T1ZK: 404---servers-not-found-12
  h_01M9GRNPPB369B4ZGNVK4PKEGG: 404---tenant-specific-server-information-not-found-5
  h_01M9GRNPPBSW84QQWZQDQ9W2ND: 5-miscellaneous-endpoints
  h_01M9GRNPPBM78D34M0SASJNCA3: 51-get-
  miscellaneous-endpoints-public_keys-encryption-explanation: overview-20
  miscellaneous-endpoints-public_keys-encryption-examples: examples-20
  miscellaneous-endpoints-public_keys-encryption-errors: errors-20
  h_01M9GRNPPC7QDZ1STHJZ6TFNDH: 52-get-
  miscellaneous-endpoints-public_keys-signing-explanation: overview-21
  miscellaneous-endpoints-public_keys-signing-examples: examples-21
  miscellaneous-endpoints-public_keys-signing-errors: errors-21
---

> **Note: Advanced support for the Minecraft Education Dedicated Server API (MESS) from our support team is limited, particularly for custom scripts, automation, and complex server configurations.**

Reference documentation for the Minecraft Education Dedicated Server API (MESS), including client, server, tooling, and public key endpoints. This documentation is intended for advanced users for use in scripting, automated setup of dedicated servers, or other complex setups.

### **Table of Contents**

- [1. Overview](#overview)
  - [1.1 How to Find Your Tenant ID](#overview-how-to-find-your-tenant-id)
  - [1.2 All Errors](#overview-all-errors)
  - [1.3 API Versions and Authentication](#overview-api-versions)
- [2. Client Endpoints](#client-endpoints)
  - [2.1 client/check_server_access](#client-endpoints-client-check_server_access)
  - [2.2 client/fetch_broadcasted_servers](#client-endpoints-client-fetch_broadcasted_servers)
  - [2.3 client/fetch_server_info](#client-endpoints-client-fetch_server_info)
  - [2.4 client/join_server](#client-endpoints-client-join_server)
  - [2.5 client/fetch_tenant_settings](#client-endpoints-client-fetch_tenant_settings)
- [3. Server Endpoints](#server-endpoints)
  - [Dedicated Server API endpoint flow](#server-endpoints-flow)
  - [3.1 server/dehost](#server-endpoints-server-dehost)
  - [3.2 server/fetch_joiner_info](#server-endpoints-server-fetch_joiner_info)
  - [3.3 server/fetch_token](#server-endpoints-server-fetch_token)
  - [3.4 server/host](#server-endpoints-server-host)
  - [3.5 server/refresh_token](#server-endpoints-server-refresh_token)
  - [3.6 server/register](#server-endpoints-server-register)
  - [3.7 server/update](#server-endpoints-server-update)
  - [3.8 server/fetch_server_info](#server-endpoints-server-fetch_server_info)
  - [3.9 server/peek_joiner_info](#server-endpoints-server-peek_joiner_info)
- [4. Tooling Endpoints](#tooling-endpoints)
  - [4.1 tooling/accept_server_invite](#tooling-endpoints-tooling-accept_server_invite)
  - [4.2 tooling/create_server_invite](#tooling-endpoints-tooling-create_server_invite)
  - [4.3 tooling/delete_server_registration](#tooling-endpoints-tooling-delete_server_registration)
  - [4.4 tooling/edit_server_info](#tooling-endpoints-tooling-edit_server_info)
  - [4.5 tooling/edit_tenant_settings](#tooling-endpoints-tooling-edit_tenant_settings)
  - [4.6 tooling/fetch_all_server_ids](#tooling-endpoints-tooling-fetch_all_server_ids)
  - [4.7 tooling/fetch_server_info](#tooling-endpoints-tooling-fetch_server_info)
  - [4.8 tooling/fetch_tenant_settings](#tooling-endpoints-tooling-fetch_tenant_settings)
  - [4.9 tooling/remove_server_connection](#tooling-endpoints-tooling-remove_server_connection)
  - [4.10 tooling/cleanup_ghost_broadcasted_servers (internal only)](#tooling-endpoints-tooling-cleanup_ghost_broadcasted_servers)
- [5. Miscellaneous Endpoints](#miscellaneous-endpoints)
  - [5.1 public_keys/encryption](#miscellaneous-endpoints-public_keys-encryption)
  - [5.2 public_keys/signing](#miscellaneous-endpoints-public_keys-signing)

------------------------------------------------------------------------

### **1 Overview**

### **1.3 API Versions and Authentication**

Send the `api-version` HTTP header with a value of `1.0`, `2.0`, or `3.0`, as supported by the endpoint. If omitted, the service uses `1.0`. The version is not part of the URL. Routes without a version-specific implementation use the same contract across the three versions.

| Endpoint | Version-specific implementations |
|----|----|
| `/client/fetch_server_info`, `/server/fetch_server_info` | 1.0, 2.0, 3.0 |
| `/client/join_server`, `/tooling/edit_server_info`, `/tooling/fetch_server_info`, `/tooling/fetch_tenant_settings` | 1.0, 2.0 |
| `/tooling/create_server_invite` | 2.0 only for successful requests; 1.0 always returns 400. |
| `/client/fetch_tenant_settings` | 1.0 only |

Use `Authorization: Bearer <token>` on authenticated requests. Client and tooling routes and the server registration and token-fetch routes use Microsoft Entra access tokens. Other server routes use MESS server tokens. Tooling routes also require a token issued to the authorized admin tooling app and are subject to endpoint-specific permissions. Public key routes require no token.

In the request examples, `method`, `endpoint`, `headers`, `parameters`, and `body` describe separate parts of an HTTP request; they are not a single payload. Send `parameters` in the query string and use `Content-Type: application/json` for JSON request bodies. The `Host` header is a hostname without a scheme; use HTTPS in the request URL. Response examples show selected fields. An empty example body (`{}`) denotes an HTTP response with no body; it is not a JSON object returned by the service.

The service also has operational health probes at `GET /`, `GET /livenessProbe`, and `GET /startUpProbe`. They are mapped to 1.0 and return 200 without a body.

### **1.1 How to Find Your Tenant ID**

The following page describes how to find your tenant ID: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant>

### **1.2 All Errors**

This section provides a consolidated reference for errors returned by the endpoints documented below.

### 400

### **400 - Cross-tenant is not enabled for this server.**

The target server is not configured to accept access from another tenant, or the requested tenant relationship does not match the server registration.

### **400 - Cross-tenant is not enabled for this tenant.**

The tenant policy does not allow cross-tenant server access, even if the target server is otherwise available.

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - IP address information incomplete.**

The connection address may be missing a required IP address or port, or one of those values may not be in a supported format.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **400 - Server is disabled. Enable server before use.**

The server registration exists, but it has been disabled in its current tenant settings and cannot perform this operation.

### **400 - Unable to decrypt the password.**

The password may not have been encrypted with the current MESS encryption public key, may not be base64 encoded correctly, or may have been corrupted.

### **400 - Unsupported transport type.**

The supplied transportType value is not recognized or is not supported by this endpoint.

### 401

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### 403

### **403 - Dedicated Server is not enabled for this tenant.**

A user with access will need to call the `tooling/edit_tenant_info` endpoint to enable the feature.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **403 - Missing or incorrect password.**

The request did not include the expected server password, or the supplied password does not match the server configuration.

### **403 - Must be server owner to perform request.**

The authenticated caller can see the server but is not the owner recorded on the server registration.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Server is not available in your tenant.**

The server exists but is not broadcast, invited, registered, or otherwise shared with the caller tenant.

### 404

### **404 - Resource(s) not found.**

One or more supplied resource identifiers may be incorrect, deleted, or outside the resources visible to the caller tenant.

### **404 - Server hosting information not found. Server may not be online.**

To bring the server back online, the server needs to call the `server/host` endpoint.

### **404 - Server invite not found.**

The invite ID may be incorrect, expired, revoked, already consumed, or associated with another tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **404 - Tenant-specific server information not found.**

While the resource may exist, you don't have the resource in your tenant. For example, if another tenant owns a server, but you don't have a guest registration in your tenant.

### 409

### **409 - Invite already sent.**

An active invite already exists for the same server and target tenant, so creating a duplicate would conflict with the existing invite.

### 500

### **500 - Internal server error.**

Additional info may be provided on the failure, but try calling again.

[↑ Back to Table of Contents](#table-of-contents)

### **2 Client Endpoints**

### **2.5 GET `/client/fetch_tenant_settings`**

Available in 1.0 only. Returns the Dedicated Server setting for the tenant in the caller's Entra access token. No query parameters or request body are needed.

Example 200 response body:

``` json
{
    "enabled": true,
    "refreshAfterSeconds": 1800
}
```

`enabled` indicates whether dedicated servers are enabled for the tenant. Wait at least `refreshAfterSeconds` before requesting settings again.

### **2.1 POST `/client/check_server_access`**

### Overview

Servers can be designated as "broadcasted" in the tenant settings. Broadcasted servers are visible to all users in a tenant by default. Servers that are not broadcasted are hidden and must be manually added to the server grid in the client's "**Servers**" menu using the "+ ADD SERVER" button shown below.

![Add Server button in the client Servers menu](https://edusupport.minecraft.net/hc/article_attachments/53708611613204)

The `client/check_server_access` endpoint verifies whether the client has access to a specific server. If access is granted, the client caches the server ID locally. The `client/fetch_server_info` endpoint can be used to retrieve details for two types of servers: those that are broadcasted to all users by the tenant, and those that the client has manually added and cached locally on the device.

**Note:**

Manually added servers are cached locally, so users will need to re-add them when using a different machine.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/client/check_server_access",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {}
}
```

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Dedicated Server is not enabled for this tenant.**

A user with access will need to call the `tooling/edit_tenant_info` endpoint to enable the feature.

### **403 - Server is not available in your tenant.**

The server exists but is not broadcast, invited, registered, or otherwise shared with the caller tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **2.2 GET `/client/fetch_broadcasted_servers`**

### Overview

Some servers can be designated as broadcasted in the tenant settings. These broadcasted servers are shown by default in the grid of server tiles in the client's "**Servers**" menu. A broadcast icon, displayed to the left of the lock and server health icons, indicates that a server is broadcasted.

![Server tile with a broadcast icon to the left of the lock and server health icons](https://edusupport.minecraft.net/hc/article_attachments/53708611615380)

In contrast, non-broadcasted servers must be added manually by the user using the "**+ ADD SERVER**" button:

![Add Server button in the client Servers menu](https://edusupport.minecraft.net/hc/article_attachments/53708611613204)

To display the full list of visible servers, the client performs the following steps:

1.  Calls the `client/fetch_broadcasted_servers` endpoint to retrieve all broadcasted server IDs for the tenant.
2.  Combines this list with any server IDs that were previously cached locally when users manually added non-broadcasted servers.
    - These cached servers would have already been verified as accessible using the `client/check_server_access` endpoint.
3.  Calls the `client/fetch_server_info` endpoint with the combined list of server IDs to retrieve the data needed to display each server in the "**Servers**" menu.

### Examples

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/client/fetch_broadcasted_servers",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    }
}
```

**Field reference**

| Field           | Type | Description                             |
|-----------------|------|-----------------------------------------|
| `Authorization` | `—`  | Replace {Entra Access Token} with yours |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "serverIdList": [
            "US8IO2XK5AHF",
            "0LPN6Z208PHE"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `serverIdList` | `—` | May also be empty in 200 responses |
| `Array item` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Dedicated Server is not enabled for this tenant.**

A user with access will need to call the `tooling/edit_tenant_info` endpoint to enable the feature.

### **2.3 POST `/client/fetch_server_info`**

### Overview

The client can retrieve status details for any number of servers using the `client/fetch_server_info` endpoint. This endpoint may be called at any of the following times:

- When the user enters the "**Servers**" menu, and the client has both:
  - Retrieved broadcasted servers using the `client/fetch_broadcasted_servers` endpoint, and
  - Loaded the cached list of manually added servers (previously verified with the `client/check_server_access` endpoint).
- When the user has idled on the "**Servers**" menu long enough that the client needs to refresh server statuses.
- When the user manually adds a new server to the grid using the "**+ ADD SERVER**" button:

![Add Server button in the client Servers menu](https://edusupport.minecraft.net/hc/article_attachments/53708611613204)

### Examples

All versions take the same body: a non-empty `serverIds` array. The examples below use 1.0 unless noted. Entries in `serverInfoDictionary` include `crossTenantAllowed`, `lastChangedUtcSeconds`, and `lastContactedUtcSeconds`. The timestamps are Unix seconds; `-1` means the event has not occurred.

In 1.0, entries also have `isPasswordProtected`, two empty ownership strings (`owningTenantId` and `owningTenantDisplayName`), and an empty `sharedWithTenants` object. In 2.0 and 3.0, `isPasscodeProtected` replaces `isPasswordProtected`, and the empty ownership and sharing fields are not returned. Version 3.0 adds `availability`: `0` means available and `1` means temporarily unavailable. For a temporarily unavailable entry, do not use the other fields as live server details.

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/client/fetch_server_info",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverIds": [
            "OHMNTT69T7XH",
            "QH2JNJUZY7YX"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `Array item` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "serverInfoDictionary": {
            "OHMNTT69T7XH": {
                "serverName": "Lorenzo's Cool Arctic Dreamhouse",
                "playerCount": 3,
                "maxPlayers": 25,
                "health": 1,
                "isBroadcasted": true,
                "isPasswordProtected": false,
                "isOwningTenant": true,
                "isEnabled": true,
                "isSharingEnabled": true
            },
            "QH2JNJUZY7YX": {
                "serverName": "Michelle's Hot Desert Dreamhouse",
                "playerCount": 2,
                "maxPlayers": 25,
                "health": -1,
                "isBroadcasted": false,
                "isPasswordProtected": false,
                "isOwningTenant": true,
                "isEnabled": false,
                "isSharingEnabled": true
            }
        }
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `serverName` | `string` | The name that will be displayed on the server tile in the client's "Servers" menu |
| `playerCount` | `int` | Current player count; reported values can range from 0 to 10,000. |
| `maxPlayers` | `int` | Reported maximum player count, from 0 to 10,000. |
| `health` | `int` | `-1` None, `0` Unhealthy, `1` Medium, `2` Healthy. |
| `isBroadcasted` | `bool` | Broadcasted servers are shown by default in the grid of server tiles in the client's "Servers" menu |
| `isPasswordProtected` | `bool` | Passwords are shared for all tenants, but can only be added or removed by the owning tenant |
| `isOwningTenant` | `bool` | If false, the server was shared with this tenant by the owning tenant |
| `isEnabled` | `bool` | If false, the tile will display as disabled in the client and will not be joinable |
| `isSharingEnabled` | `bool` | If false, the share button will not be shown on the server tile in the client's "Servers" menu |

**Note:**

This client endpoint returns 200 even if it cannot return details for every requested ID. In 1.0 and 2.0, inaccessible entries are omitted. In 3.0, permanently removed entries are omitted, while entries classified as temporarily unavailable are returned as stubs. The dictionary can be empty.

Example 200 response when only one server is returned (1.0):

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "serverInfoDictionary": {
            "OHMNTT69T7XH": {
                "serverName": "Lorenzo's Cool Arctic Dreamhouse",
                "playerCount": 3,
                "maxPlayers": 25,
                "health": 0,
                "isBroadcasted": true,
                "isPasswordProtected": false,
                "isOwningTenant": true,
                "isEnabled": true,
                "isSharingEnabled": true
            }
        }
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `serverName` | `string` | The name that will be displayed on the server tile in the client's "Servers" menu |
| `playerCount` | `int` | Current player count; reported values can range from 0 to 10,000. |
| `maxPlayers` | `int` | Reported maximum player count, from 0 to 10,000. |
| `health` | `int` | `-1` None, `0` Unhealthy, `1` Medium, `2` Healthy. |
| `isBroadcasted` | `bool` | Broadcasted servers are shown by default in the grid of server tiles in the client's "Servers" menu |
| `isPasswordProtected` | `bool` | Passwords are shared for all tenants, but can only be added or removed by the owning tenant |
| `isOwningTenant` | `bool` | If false, the server was shared with this tenant by the owning tenant |
| `isEnabled` | `bool` | If false, the tile will display as disabled in the client and will not be joinable |
| `isSharingEnabled` | `bool` | If false, the share button will not be shown on the server tile in the client's "Servers" menu |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **404 - Resource(s) not found.**

One or more supplied resource identifiers may be incorrect, deleted, or outside the resources visible to the caller tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **404 - Tenant-specific server information not found.**

While the resource may exist, you don't have the resource in your tenant. For example, if another tenant owns a server, but you don't have a guest registration in your tenant.

### **500 - Internal server error.**

Additional info may be provided on the failure, but try calling again.

### **2.4 POST `/client/join_server`**

### Overview

When the user clicks the "**PLAY**" button on a server tile in the "**Servers**" screen, the client begins the join flow.

1.  If the server requires a password, the user is prompted to enter it. If a password is provided, the client encrypts it.
2.  The client then calls the `client/join_server` endpoint to request a connection from MESS.
3.  If MESS responds with approval, the client proceeds to contact the server using the `joinerToHostNonce` provided in the response.
4.  The client retains the `hostToJoinerNonce` for later validation.

### **Details**

During the handshake phase:

- The server verifies that the `joinerToHostNonce` sent by the client matches the one the server received from MESS.
- The client verifies that the `hostToJoinerNonce` sent by the server matches the one the client received from MESS.

**Tip:**

The `password` field must be encrypted using the public key retrieved from the `public_keys/encryption` endpoint and then base64 encoded.

### Examples

Both versions require `serverId` and `connectionInfo`. For RakNet, send `transportType: 0` in `connectionInfo` and omit `transportInfo` or set it to null. The host address is returned by the service; do not send it in the join request.

Version 1.0 uses `password` (encrypt with RSA-OAEP SHA-256 and Base64-encode). In 2.0, send `api-version: 2.0` and use `passcode` instead: 1 to 32 ASCII letters or digits, sent without client-side encryption over HTTPS. Omit the credential for unprotected servers. In 2.0, a missing or incorrect passcode for a protected server returns 403. The success response is the same in both versions.

Example request (1.0):

``` json
{
    "method": "POST",
    "endpoint": "/client/join_server",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC",
        "connectionInfo": { "transportType": 0 },
        "password": "<encrypted password>"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |
| `password` | `string?` | Optional, only required if the server is password protected |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "connectionInfo": {
            "transportType": 0,
            "transportInfo": {
                "ip": "192.168.1.1:25565"
            }
        },
        "sessionToken": "<session token>",
        "joinerToHostNonce": "8a2cbf5c-311c-48a5-b990-38cc6bd88afc",
        "hostToJoinerNonce": "d54225f7-9e9a-4a4c-9c71-358a14ecef9e"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `transportType` | `int` | Internal meaning and will change in the future |
| `ip` | `string - IP, optionally including port` | The IP address the joiner should use to connect to the host machine |
| `sessionToken` | `string - Session Token` | Uniquely identifies the join operation so the host can map the client's session to the nonce pair |
| `joinerToHostNonce` | `string - UUIDv4 Nonce` | Sent by the joiner to the host as expected proof the joiner got it from MESS |
| `hostToJoinerNonce` | `string - UUIDv4 Nonce` | Sent by the host to the joiner as expected proof the host got it from MESS |

### Errors

### **400 - Unable to decrypt the password.**

The password may not have been encrypted with the current MESS encryption public key, may not be base64 encoded correctly, or may have been corrupted.

### **400 - Server is disabled. Enable server before use.**

The server registration exists, but it has been disabled in its current tenant settings and cannot perform this operation.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Missing or incorrect password.**

The request did not include the expected server password, or the supplied password does not match the server configuration.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **404 - Tenant-specific server information not found.**

While the resource may exist, you don't have the resource in your tenant. For example, if another tenant owns a server, but you don't have a guest registration in your tenant.

### **404 - Server hosting information not found. Server may not be online.**

To bring the server back online, the server needs to call the `server/host` endpoint.

[↑ Back to Table of Contents](#table-of-contents)

### **3 Server Endpoints**

### **3.8 GET `/server/fetch_server_info`**

Poll this endpoint to find out whether the calling server can stay online and which guest tenants may stay connected. It takes a MESS server token, no query parameters, and no request body. Use the returned `retryAfterSeconds` to schedule the next poll (currently 30 seconds).

All versions return `retryAfterSeconds`, `serverName`, and `maxPlayers`. Version 1.0 also returns `isEnabled` (true only when the server is allowed to run) and `guestTenantIds` (only tenants currently allowed to remain connected). Versions 2.0 and 3.0 replace those two fields with `status` and `guestTenantStatuses`, a map keyed by guest tenant ID. Version 3.0 adds `tenantChatDisabled`, a map for the owner and every guest tenant listed in `guestTenantStatuses`; a tenant with no chat setting defaults to false.

Example HTTP request and 3.0 response body:

    GET /server/fetch_server_info HTTP/1.1
    Host: dedicatedserver.minecrafteduservices.com
    Authorization: Bearer <MESS server token>
    api-version: 3.0

``` json
{
    "status": 1,
    "guestTenantStatuses": { "8f7aa7ad-8188-4051-aa33-4dfb400c0f55": 0 },
    "tenantChatDisabled": {
        "4b4d7f0a-0f13-41be-85f8-b10500881a69": true,
        "8f7aa7ad-8188-4051-aa33-4dfb400c0f55": false
    },
    "retryAfterSeconds": 30,
    "serverName": "Arctic Dreamhouse",
    "maxPlayers": 25
}
```

`status`: `0` None, `1` Allowed, `2` ServerDisabled, `3` TenantServersDisabled, `4` Removed.

Values in `guestTenantStatuses`: `0` Allowed, `1` OwnerDisallowed, `2` GuestTenantServersDisabled, `3` GuestTenantCrossTenantDisabled, `4` GuestServerRemoved, `5` GuestServerDisabled, `6` OwnerSharingPaused.

Returns 403 when the token tenant does not own the server, or 404 when no global registration exists. If the global registration exists but the owner tenant's server record is missing, the endpoint returns 200 with a removed status (or `isEnabled: false` in 1.0).

### **3.9 GET `/server/peek_joiner_info`**

Checks whether the calling server has queued joiners without clearing the queue. Use a MESS server token. No query parameters or body are needed. A 200 response is plain text: `true` if one or more joiners are queued, otherwise `false`. Returns 404 if hosting information does not exist. Use [`/server/fetch_joiner_info`](#server-endpoints-server-fetch_joiner_info) to retrieve and clear the queue.

### **Dedicated Server API endpoint flow**

<figure class="kb-endpoints-diagram">
<img src="https://edusupport.minecraft.net/hc/article_attachments/53708548583828" alt="Flow diagram for the Dedicated Server API server endpoints" />
<figcaption>Dedicated Server API endpoint flow</figcaption>
</figure>

### **3.1 POST `/server/dehost`**

### Overview

After a successful call to the `server/host` endpoint, the dedicated server should gracefully shut down by calling the `server/dehost` endpoint, which marks the server registration as offline.

If the server shuts down without calling `server/dehost`, MESS will continue attempting to connect clients to it. However, if MESS receives no further communication from the server via `server/host`, `server/fetch_joiner_info`, or `server/update` within 1 hour, it will assume the server is unavailable (e.g., due to a crash or lost connectivity). At that point, MESS will stop routing clients to the server until a new `server/host` request is received.

**Note:**

This endpoint automatically sets the server health to `0` (Unhealthy) (default offline value signifying 0% healthy).

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/server/dehost",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {MESS Server Token}"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Use the current MESS server token from `/server/register`, `/server/fetch_token`, or `/server/refresh_token`. |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {}
}
```

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **3.2 GET `/server/fetch_joiner_info`**

### Overview

After a successful `server/host` endpoint call, the server should periodically call the `server/fetch_joiner_info` endpoint to check for clients attempting to join.

This exchange of joiner information is one half of the NAT punch-through process. The other half occurs when MESS returns the server's connection info (originally provided in the `server/host` endpoint request) to the client in the response to the `client/join_server` endpoint call.

By sharing each party's connection info, both the client and server can initiate communication, allowing them to punch through NAT restrictions, provided no firewall rules block the traffic.

### **Details**

During the handshake phase:

- The server verifies that the `joinerToHostNonce` sent by the client matches the one the server received from MESS.
- The client verifies that the `hostToJoinerNonce` sent by the server matches the one the client received from MESS.

### Examples

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/server/fetch_joiner_info",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {MESS Server Token}"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Use the current MESS server token from `/server/register`, `/server/fetch_token`, or `/server/refresh_token`. |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
      "joinerSessions": [
        {
            "sessionToken": "<session token>",
            "joinerToHostNonce": "8a2cbf5c-311c-48a5-b990-38cc6bd88afc",
            "hostToJoinerNonce": "d54225f7-9e9a-4a4c-9c71-358a14ecef9e"
        },
        {
            "sessionToken": "<session token>",
            "joinerToHostNonce": "3157ecef-bd54-4d68-9cc6-ee13535c2924",
            "hostToJoinerNonce": "2428f2a5-0ad4-4746-b1c5-630adc7171eb"
        }
      ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `joinerSessions` | `array` | Queued joiner sessions, or an empty array if no joiners are queued. |
| `General` | `—` | First joiner info |
| `sessionToken` | `string - Session Token` | Uniquely identifies the join operation so the host can map the client's session to the nonce pair |
| `joinerToHostNonce` | `string - UUIDv4 Nonce` | Sent by the joiner to the host as expected proof the joiner got it from MESS |
| `hostToJoinerNonce` | `string - UUIDv4 Nonce` | Sent by the host to the joiner as expected proof the host got it from MESS |
| `General` | `—` | Second joiner info |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **404 - Server hosting information not found. Server may not be online.**

To bring the server back online, the server needs to call the `server/host` endpoint.

### **3.3 GET `/server/fetch_token`**

### Overview

After calling the `server/register` endpoint, the dedicated server caches the MESS server token to disk. If the server goes offline or shuts down before refreshing the token via the `server/refresh_token` endpoint, it can obtain a new one using the `server/fetch_token` endpoint.

To fetch a new token, the server must provide a valid Entra token and the server ID of a registration owned by the caller's tenant. MESS will return a new server token, which can then be used for subsequent `server/...` endpoint calls.

**Note:**

Server token expiration dates are in UTC time.

### Examples

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/server/fetch_token",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "X-Request-ID": "044918a2-e33a-4461-85a9-37d2f3ee9d42",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "parameters": {
        "serverId": "6VQEFN5BNSGC"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `X-Request-ID` | `string` | Can be any string, but should be unique for each request, so in practice is a random UUIDv4 |
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": "<string - JWT>"
}
```

**Field reference**

| Field  | Type | Description                        |
|--------|------|------------------------------------|
| `body` | `—`  | Contains "serverToken": \<string\> |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Dedicated Server is not enabled for this tenant.**

A user with access will need to call the `tooling/edit_tenant_info` endpoint to enable the feature.

### **403 - Server is not available in your tenant.**

The server exists but is not broadcast, invited, registered, or otherwise shared with the caller tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **3.4 POST `/server/host`**

### Overview

After launch, once the dedicated server has obtained a valid MESS server token, whether via `server/register`, `server/refresh_token`, or `server/fetch_token`, and has finished loading the world, it must call the `server/host` endpoint to notify MESS that it is ready to accept client connections.

**Note:**

This endpoint resets health to `-1` (None). Use `/server/update` to report the current health. Calling `/server/host` again replaces the existing hosting session and starts a new, empty joiner queue.

**Tip:**

Calling `server/host` multiple times is allowed and will still succeed if the server is already active.

This behavior is intentional. MESS always uses the most recent IP and connection data provided by the server. Repeated calls to `server/host` allow the system to keep that information up to date (for example, if the server were to close and reopen on another VM with a new IP).

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/server/host",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {MESS Server Token}"
    },
    "body": {
        "connectionInfo": {
            "transportType": 0,
            "transportInfo": {
                "ip": "192.168.1.1:25565"
            }
        }
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Use the current MESS server token from `/server/register`, `/server/fetch_token`, or `/server/refresh_token`. |
| `transportType` | `int` | Internal meaning and will change in the future |
| `ip` | `string - IP, optionally including port` | The IP address the joiner should use to connect to the host machine |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {}
}
```

### Errors

### **400 - Unsupported transport type.**

The supplied transportType value is not recognized or is not supported by this endpoint.

### **400 - IP address information incomplete.**

The connection address may be missing a required IP address or port, or one of those values may not be in a supported format.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **3.5 POST `/server/refresh_token`**

### Overview

After calling the `server/register` endpoint, the dedicated server caches the MESS server token to disk. If the token is still valid, the server can use the `server/refresh_token` endpoint to obtain a new one. Given a valid MESS server token, MESS will return a refreshed token that can be used for subsequent `server/...` endpoint calls.

**Note:**

Server token expiration dates are in UTC time.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/server/refresh_token",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "X-Request-ID": "044918a2-e33a-4461-85a9-37d2f3ee9d42",
        "Authorization": "Bearer {MESS Server Token}"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `X-Request-ID` | `string` | Can be any string, but should be unique for each request, so in practice is a random UUIDv4 |
| `Authorization` | `—` | Use the current MESS server token from `/server/register`, `/server/fetch_token`, or `/server/refresh_token`. |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": "<string - JWT>"
}
```

**Field reference**

| Field  | Type | Description                        |
|--------|------|------------------------------------|
| `body` | `—`  | Contains "serverToken": \<string\> |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **3.6 POST `/server/register`**

### Overview

This is the first call in the server flow. Given a valid Entra token, MESS returns a server token and a globally unique server ID, which identify the server and authenticate subsequent MESS-token server calls. `/server/fetch_token` uses an Entra access token instead.

**Note:**

Server token expiration dates are in UTC time.

When this call succeeds, MESS creates a new server registration and assigns ownership to the caller's tenant.

**Note:**

New registrations are disabled by default, meaning the `tooling/edit_server_info` endpoint must be called to set the registration to enabled before clients can connect to the server. Additionally, server owners will likely want to customize the default values for the server's other properties, such as the server's name.

Although the registration is tenant-owned, the server ID is globally unique across all tenants. This uniqueness enables cross-tenant play, if that feature is enabled.

**Note:**

Here in `server/register`, the response JWT contains both the `serverToken` and the `serverId` fields. However, in both `server/refresh_token` and `server/fetch_token`, the response JWT only contains the `serverToken` field and not the `serverId` field.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/server/register",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "X-Request-ID": "044918a2-e33a-4461-85a9-37d2f3ee9d42",
        "Authorization": "Bearer {Entra Access Token}"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `X-Request-ID` | `string` | Can be any string, but should be unique for each request, so in practice is a random UUIDv4 |
| `Authorization` | `—` | Replace {Entra Access Token} with yours |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": "<string - JWT>"
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `body` | `—` | Contains "serverToken": \<string\>, "serverId": \<string - Server ID\> |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Dedicated Server is not enabled for this tenant.**

A user with access will need to call the `tooling/edit_tenant_info` endpoint to enable the feature.

### **3.7 POST `/server/update`**

### Overview

The server should use the `server/update` endpoint to report its status to MESS. This status information is then relayed to clients viewing the server in their "**Servers**" menu.

The `server/update` endpoint should be called whenever a property that affects the client display changes. However, it should not be called excessively and should be throttled to a minimum of 10 seconds between calls to avoid spamming.

**Tip:**

Supply at least one of `playerCount`, `maxPlayers`, and `health`. Both player counts accept integers from 0 to 10,000. Health values are `-1` (None), `0` (Unhealthy), `1` (Medium), and `2` (Healthy).

The values included in the body of this request are used by the client to display elements such as the "**12**" for playerCount, "**25**" for maxPlayers, and the full green bars representing `health` in the following example server tile.

![Server tile showing 12 players, a 25-player capacity, and full green health bars](https://edusupport.minecraft.net/hc/en-us/articles/server-tile-button.png)

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/server/update",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {MESS Server Token}"
    },
    "body": {
        "playerCount": 12,
        "maxPlayers": 25,
        "health": 2
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Use the current MESS server token from `/server/register`, `/server/fetch_token`, or `/server/refresh_token`. |
| `playerCount` | `int?` | Optional integer from 0 to 10,000. |
| `maxPlayers` | `int?` | Optional integer from 0 to 10,000. |
| `health` | `int` | Optional: `-1` None, `0` Unhealthy, `1` Medium, `2` Healthy. |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {}
}
```

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

[↑ Back to Table of Contents](#table-of-contents)

### **4 Tooling Endpoints**

### **4.10 POST `/tooling/cleanup_ghost_broadcasted_servers`**

Internal only; not available for customer automation. This temporary maintenance route removes broadcast entries for servers that no longer exist. It requires the authorized admin tooling app, tenant admin permissions, and an eligible internal tenant. It takes no request body and returns the counts `tenantsScanned`, `tenantsUpdated`, and `idsRemoved` on success.

### **4.1 POST `/tooling/accept_server_invite`**

### Overview

Tenant admins can use the `tooling/accept_server_invite` endpoint to accept a server registration invitation sent from another tenant. Once accepted, the invited tenant gains guest access to the specified server registration and can use it within their environment, subject to the permissions defined by the owning tenant.

This endpoint only works if the `crossTenantAllowed` tenant setting in the owning and guest tenants and the `crossTenantAllowed` server setting in the owning tenant are set to true.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/accept_server_invite",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "parameters": {
        "onBehalfOfTenantId": "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `onBehalfOfTenantId` | `string? - UUIDv4 Tenant ID` | Optional, and if provided, applies the request to the provided target tenant, rather than the tenant of the calling user |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "data": {}
}
```

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **400 - Cross-tenant is not enabled for this server.**

The target server is not configured to accept access from another tenant, or the requested tenant relationship does not match the server registration.

### **400 - Cross-tenant is not enabled for this tenant.**

The tenant policy does not allow cross-tenant server access, even if the target server is otherwise available.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Must be server owner to perform request.**

The authenticated caller can see the server but is not the owner recorded on the server registration.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **404 - Server invite not found.**

The invite ID may be incorrect, expired, revoked, already consumed, or associated with another tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **4.2 POST `/tooling/create_server_invite`**

### Overview

Tenant admins can use the `tooling/create_server_invite` endpoint to invite another tenant to join a specific server registration as a guest. The invited tenant gains limited access to the server registration and can use it within their own environment.

This endpoint requires that the owning tenant has the `crossTenantAllowed` tenant and server settings enabled.

Guest tenants can override only the `serverName` and toggle the server on or off for their own tenant. However, if the owning tenant disables the server, it is disabled for all tenants, including guests.

### Examples

Send `api-version: 2.0`. Version 1.0, including requests that omit the version header, returns 400 and directs callers to 2.0. Provide a non-empty `guestTenantIds` array.

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/create_server_invite",
    "headers": {
        "api-version": "2.0",
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC",
        "guestTenantIds": [
            "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The ID of the owned server to which the invited tenant will have guest access |
| `guestTenantIds` | `list<string - UUIDv4 Tenant ID>` | The IDs of the tenants that will be granted guest access to the specified server |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "data": {}
}
```

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **400 - Cross-tenant is not enabled for this tenant.**

The tenant policy does not allow cross-tenant server access, even if the target server is otherwise available.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **409 - Invite already sent.**

An active invite already exists for the same server and target tenant, so creating a duplicate would conflict with the existing invite.

### **4.3 POST `/tooling/delete_server_registration`**

### Overview

Tenant admins should use the `tooling/delete_server_registration` endpoint to permanently remove server registrations that are no longer needed. If the deleted registration is the owning registration, all guest registrations associated with it will also be removed. **Because of this, the endpoint should be used with caution.**

**Tip:**

If a server instance previously acquired a server ID via `server/register`, and the owning server registration for that ID is later deleted using `tooling/delete_server_registration`, the cached server ID stored on disk, typically located next to the server executable, must also be manually deleted to trigger a call to `server/register`.

If there is a chance the server may be needed again in the future, consider disabling the registration using the `tooling/edit_server_info` endpoint instead.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/delete_server_registration",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "data": {}
}
```

**Note:**

It is also possible to receive a 204 or 206 response, both of which are successes, but with different internal meanings.

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **500 - Internal server error.**

Additional info may be provided on the failure, but try calling again.

### **4.4 POST `/tooling/edit_server_info`**

### Overview

After the `server/register` endpoint is called to set up a server, a tenant admin must use this endpoint to enable the server registration before clients are allowed to join.

The server's properties can be updated either individually or all at once in a single request.

**Tip:**

The `password` field must be encrypted using the public key retrieved from the `public_keys/encryption` endpoint and then base64 encoded.

### Examples

Version 1.0 sets an RSA-OAEP SHA-256 encrypted, Base64-encoded `password` or removes protection with `disablePasswordProtection: true`. Version 2.0 uses `passcode` (1 to 32 ASCII letters or digits, sent without client-side encryption over HTTPS) or `disablePasscodeProtection: true`. To set or replace the credential, provide the appropriate field and omit the disable flag. To remove it, set the disable flag to true and omit the credential.

Example request as the owning tenant:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/edit_server_info",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "parameters": {
        "onBehalfOfTenantId": "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC",
        "serverName": "Lorenzo's VERY Cool Arctic Dreamhouse",
        "enabled": true,
        "sharingEnabled": true,
        "crossTenantAllowed": true,
        "isBroadcasted": true,
        "password": "<encrypted password>"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `onBehalfOfTenantId` | `string? - UUIDv4 Tenant ID` | Optional, and if provided, applies the request to the provided target tenant, rather than the tenant of the calling user |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |
| `serverName` | `string?` | The name that will be displayed on the server tile in the client's "Servers" menu |
| `enabled` | `bool?` | If false, the tile will display as disabled in the client and will not be joinable |
| `sharingEnabled` | `bool?` | If false, the share button will not be shown on the server tile in the client's "Servers" menu |
| `crossTenantAllowed` | `bool?` | If false, guest tenants cannot join the server |
| `isBroadcasted` | `bool?` | Broadcasted servers are shown by default in the grid of server tiles in the client's "Servers" menu |
| `disablePasswordProtection` | `bool?` | If true, removes any password from the server |
| `password` | `string?` | A password required to join for all tenants that have access to the server (cannot be provided if \`disablePasswordProtection\` is also provided and \`true\`) |

Example request as a guest tenant (a tenant that has accepted a server invite from the owning tenant):

``` json
{
    "method": "POST",
    "endpoint": "/tooling/edit_server_info",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverId": "6VQEFN5BNSGC",
        "serverName": "Lorenzo's VERY Cool Arctic Dreamhouse",
        "enabled": true,
        "sharingEnabled": true,
        "isBroadcasted": true
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |
| `serverName` | `string?` | The name that will be displayed on the server tile in the client's "Servers" menu |
| `enabled` | `bool?` | If false, the tile will display as disabled in the client and will not be joinable |
| `sharingEnabled` | `bool?` | If false, the share button will not be shown on the server tile in the client's "Servers" menu |
| `isBroadcasted` | `bool?` | Broadcasted servers are shown by default in the grid of server tiles in the client's "Servers" menu |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "data": {}
}
```

### Errors

### **400 - Unable to decrypt the password.**

The password may not have been encrypted with the current MESS encryption public key, may not be base64 encoded correctly, or may have been corrupted.

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **404 - Tenant-specific server information not found.**

While the resource may exist, you don't have the resource in your tenant. For example, if another tenant owns a server, but you don't have a guest registration in your tenant.

### **4.5 POST `/tooling/edit_tenant_settings`**

### Overview

To use dedicated servers, tenant admins must first call this endpoint to enable the feature for their tenant. This endpoint allows tenant-specific configuration of dedicated server settings.

Two important fields in this request are `upsertPartnerPermissions` and `onBehalfOfTenantId`. The `upsertPartnerPermissions` field allows a tenant to specify partner tenants. The `onBehalfOfTenantId` field allows partner tenants to configure settings on tenants that have granted them permission.

**Note:**

By default, the dedicated server feature is completely disabled for all tenants. Likewise, no partner relationships are defined by default, meaning tenant admins have full and exclusive control over their own tenant's server configuration.

Admins can choose to delegate some of this control by enabling the feature and defining partner tenants. However, they should carefully consider the risks of exposing server configuration access to teachers or external partners.

**Tip:**

The `upsertPartnerPermissions` and `removePartnerPermissions` properties must use the tenant IDs of server configuration partner who have been officially approved by Minecraft Education.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/edit_tenant_settings",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "parameters": {
        "onBehalfOfTenantId": "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
    },
    "body": {
        "addBroadcastedServers": [
            "QH2JNJUZY7YX"
        ],
        "removeBroadcastedServers": [
            "OHMNTT69T7XH"
        ],
        "dedicatedServerEnabled": false,
        "teachersAllowed": true,
        "crossTenantAllowed": false,
        "upsertPartnerPermissions": {
            "8f7aa7ad-8188-4051-aa33-4dfb400c0f55": 0,
            "f7751dd5-2b0f-41e1-8228-446deac879f6": 1
        },
        "removePartnerPermissions": [
            "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `upsertPartnerPermissions` | `dict<string - UUIDv4 Tenant ID, int - Partner Permission Level>?` | Allows the specified partner tenants to make edits to certain properties of the calling tenant |
| `removePartnerPermissions` | `list<string - UUIDv4 Tenant ID>?` | Makes the partner tenants with the provided IDs unable to make edits to any properties of the calling tenant |
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `onBehalfOfTenantId` | `string? - UUIDv4 Tenant ID` | Optional, and if provided, applies the request to the provided target tenant, rather than the tenant of the calling user |
| `addBroadcastedServers` | `list<string - Server ID>?` | Makes the servers with the provided IDs show by default in clients of the tenant |
| `Array item` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |
| `removeBroadcastedServers` | `list<string - Server ID>?` | Makes the servers with the provided IDs not show by default in clients of the tenant |
| `dedicatedServerEnabled` | `bool?` | If false, users in the tenant will be unable to join servers or access the "Servers" menu in the client |
| `teachersAllowed` | `bool?` | If true, users with a faculty license to Minecraft Education in the tenant will be allowed to set up and configure dedicated servers (instead of only users with the Global Administrator role in Azure) |
| `crossTenantAllowed` | `bool?` | If false, guest tenants cannot join the server |
| `General` | `string - UUIDv4 Partner Tenant ID` | The tenant ID of a server configuration partner who has been officially approved by Minecraft Education |
| `8f7aa7ad-8188-4051-aa33-4dfb400c0f55` | `int - Partner permission level` | 0 = FullManagement (can manage all tenant settings except partner permission edits), 1 = ESports (can set up connections and edit the broadcasted servers list only) |
| `Array item` | `string - UUIDv4 Partner Tenant ID` | The tenant ID of a server configuration partner who has been officially approved by Minecraft Education |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "data": {}
}
```

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **4.6 GET `/tooling/fetch_all_server_ids`**

### Overview

Tenant admins can use this endpoint to retrieve all server IDs associated with their tenant. This includes both owned registrations and guest registrations.

### Examples

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/tooling/fetch_all_server_ids",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    }
}
```

**Field reference**

| Field           | Type | Description                             |
|-----------------|------|-----------------------------------------|
| `Authorization` | `—`  | Replace {Entra Access Token} with yours |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "serverIdList": [
            "US8IO2XK5AHF",
            "0LPN6Z208PHE"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `serverIdList` | `—` | May also be empty in 200 responses |
| `Array item` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

### Errors

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **4.7 POST `/tooling/fetch_server_info`**

### Overview

Although the `client/fetch_server_info` and `tooling/fetch_server_info` endpoints return similar data, `tooling/fetch_server_info` is designed specifically for tenant admins and supports cross-tenant access, provided the caller is authorized.

This endpoint allows tenant admins to retrieve status details for any number of servers, including:

- Servers registered under their own tenant.
- Servers from partner tenants that have granted them access.

### Examples

Both versions accept a non-empty `serverIds` array and return a `serverInfoDictionary` keyed by server ID. Use `api-version: 2.0` to receive `passcode` (a string or null) instead of the 1.0 boolean `isPasswordProtected`. Treat returned passcodes as credentials and do not log them. Both versions include `crossTenantAllowed`, `lastChangedUtcSeconds`, `lastContactedUtcSeconds`, `owningTenantId`, `owningTenantDisplayName`, and `sharedWithTenants`. The timestamps are Unix seconds, with `-1` indicating that the event has not occurred. `sharedWithTenants` maps guest tenant IDs to connection states (`0` enabled, `1` disabled) and is populated for the owning tenant.

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/fetch_server_info",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "parameters": {
        "onBehalfOfTenantId": "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
    },
    "body": {
        "serverIds": [
            "OHMNTT69T7XH",
            "QH2JNJUZY7YX"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `onBehalfOfTenantId` | `string? - UUIDv4 Tenant ID` | Optional, and if provided, applies the request to the provided target tenant, rather than the tenant of the calling user |
| `Array item` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "serverInfoDictionary": {
            "OHMNTT69T7XH": {
                "serverName": "Lorenzo's Cool Arctic Dreamhouse",
                "playerCount": 3,
                "maxPlayers": 25,
                "health": 1,
                "isBroadcasted": true,
                "isPasswordProtected": false,
                "isOwningTenant": true,
                "isEnabled": true,
                "isSharingEnabled": true
            },
            "QH2JNJUZY7YX": {
                "serverName": "Michelle's Hot Desert Dreamhouse",
                "playerCount": 2,
                "maxPlayers": 25,
                "health": 2,
                "isBroadcasted": false,
                "isPasswordProtected": false,
                "isOwningTenant": true,
                "isEnabled": false,
                "isSharingEnabled": true
            }
        }
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `OHMNTT69T7XH` |  |  |
| `serverName` | `string` | The name that will be displayed on the server tile in the client's "Servers" menu |
| `playerCount` | `int` | Current player count; reported values can range from 0 to 10,000. |
| `maxPlayers` | `int` | Reported maximum player count, from 0 to 10,000. |
| `health` | `int` | `-1` None, `0` Unhealthy, `1` Medium, `2` Healthy. |
| `isBroadcasted` | `bool` | Broadcasted servers are shown by default in the grid of server tiles in the client's "Servers" menu |
| `isPasswordProtected` | `bool` | Passwords are shared for all tenants, but can only be added or removed by the owning tenant |
| `isOwningTenant` | `bool` | If false, the server was shared with this tenant by the owning tenant |
| `isEnabled` | `bool` | If false, the tile will display as disabled in the client and will not be joinable |
| `isSharingEnabled` | `bool` | If false, the share button will not be shown on the server tile in the client's "Servers" menu |

Example 206 response:

``` json
{
    "response_code": "206",
    "headers": {},
    "body": {
        "serverInfoDictionary": {
            "QH2JNJUZY7YX": {
                "serverName": "Michelle's Hot Desert Dreamhouse",
                "playerCount": 2,
                "maxPlayers": 25,
                "health": -1,
                "isBroadcasted": false,
                "isPasswordProtected": false,
                "isOwningTenant": true,
                "isEnabled": false,
                "isSharingEnabled": true
            }
        }
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `QH2JNJUZY7YX` |  |  |
| `serverName` | `string` | The name that will be displayed on the server tile in the client's "Servers" menu |
| `playerCount` | `int` | Current player count; reported values can range from 0 to 10,000. |
| `maxPlayers` | `int` | Reported maximum player count, from 0 to 10,000. |
| `health` | `int` | `-1` None, `0` Unhealthy, `1` Medium, `2` Healthy. |
| `isBroadcasted` | `bool` | Broadcasted servers are shown by default in the grid of server tiles in the client's "Servers" menu |
| `isPasswordProtected` | `bool` | Passwords are shared for all tenants, but can only be added or removed by the owning tenant |
| `isOwningTenant` | `bool` | If false, the server was shared with this tenant by the owning tenant |
| `isEnabled` | `bool` | If false, the tile will display as disabled in the client and will not be joinable |
| `isSharingEnabled` | `bool` | If false, the share button will not be shown on the server tile in the client's "Servers" menu |

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **403 - Must be server owner to perform request.**

The authenticated caller can see the server but is not the owner recorded on the server registration.

### **404 - Resource(s) not found.**

One or more supplied resource identifiers may be incorrect, deleted, or outside the resources visible to the caller tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **404 - Tenant-specific server information not found.**

While the resource may exist, you don't have the resource in your tenant. For example, if another tenant owns a server, but you don't have a guest registration in your tenant.

### **4.8 GET `/tooling/fetch_tenant_settings`**

### Overview

Admins can use this endpoint to view tenant settings for their own tenant. This endpoint can also be used to view the tenant settings of a given target tenant as long as the target tenant has granted partner access to the caller's tenant.

### Examples

The example below uses 1.0, where `ServerInvitesReceived` is an array of server IDs. In 2.0, it is an object keyed by server ID. Each value contains `InvitingTenantId` and `ServerName`. The other response fields are unchanged. This endpoint uses PascalCase response property names. For example, the 2.0 value of `ServerInvitesReceived` can be:

``` json
{
    "US8IO2XK5AHF": {
        "InvitingTenantId": "8f7aa7ad-8188-4051-aa33-4dfb400c0f55",
        "ServerName": "Arctic Dreamhouse"
    }
}
```

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/tooling/fetch_tenant_settings",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "parameters": {
        "onBehalfOfTenantId": "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `onBehalfOfTenantId` | `string? - UUIDv4 Tenant ID` | Optional, and if provided, applies the request to the provided target tenant, rather than the tenant of the calling user |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {
        "BroadcastedServers": [
            "US8IO2XK5AHF",
            "0LPN6Z208PHE"
        ],
        "DedicatedServerEnabled": true,
        "CrossTenantAllowed": true,
        "ServerInvitesSent": {
            "8f7aa7ad-8188-4051-aa33-4dfb400c0f55": { "US8IO2XK5AHF": 1780000000 },
            "f7751dd5-2b0f-41e1-8228-446deac879f6": { "0LPN6Z208PHE": 1780003600 }
        },
        "ServerInvitesReceived": [
            "US8IO2XK5AHF"
        ],
        "TeachersAllowed": false,
        "PartnerPermissions": {
            "8f7aa7ad-8188-4051-aa33-4dfb400c0f55": 0
        }
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `broadcastedServers` | `—` | May also be empty in 200 responses |
| `Array item` | `string - Server ID` | The globally unique 12 digit alphanumeric case-insensitive ID of the server (conventionally written with uppercase letters for consistency) |
| `General` | `—` | This is where the body ends for partners who can only edit the broadcasted servers list |
| `dedicatedServerEnabled` | `bool` | If false, users in the tenant will be unable to join servers or access the "Servers" menu in the client |
| `crossTenantAllowed` | `bool` | If false, guest tenants cannot join the server |
| `General` | `—` | This is where the body ends for partners who can also edit basic tenant settings |
| `General` | `string - UUIDv4 Partner Tenant ID` | The tenant ID of a server configuration partner who has been officially approved by Minecraft Education |
| `ServerInvitesSent` | `object` | Maps each invited tenant ID to an object mapping server IDs to the Unix timestamp in seconds when each invite was sent. |
| `General` | `—` | This is where the body ends for partners who can also create guest tenant connections for servers |
| `teachersAllowed` | `bool` | If true, users with a faculty license to Minecraft Education in the tenant will be allowed to set up and configure dedicated servers (instead of only users with the Global Administrator role in Azure) |
| `8f7aa7ad-8188-4051-aa33-4dfb400c0f55` | `int - Partner permission level` | 0 = FullManagement (can manage all tenant settings except partner permission edits), 1 = ESports (can set up connections and edit the broadcasted servers list only) |
| `General` | `—` | This is where the body ends for owners |

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **403 - Insufficient partner permissions.**

The user does not have the partner role necessary to configure the given server of the target tenant.

### **4.9 POST `/tooling/remove_server_connection`**

### Overview

Tenant admins can use the `tooling/remove_server_connection` endpoint to remove a server registration connection between their tenant and another tenant. This endpoint supports two scenarios:

- Pending invites: If the connection is still in a pending state (i.e., not yet accepted), the invite is removed from the owning tenant's outgoing server invite list.
- Accepted guest access: If the connection has already been established, the guest tenant is removed from the server's guest list, and the corresponding guest registration is deleted for that tenant.

If the calling tenant is the owner, they can remove pending invites they previously sent. If the calling tenant is the guest, they can remove their own access, including pending invites.

This operation effectively revokes guest access to the server for the specified tenant, whether the connection was pending or active.

### Examples

Example request:

``` json
{
    "method": "POST",
    "endpoint": "/tooling/remove_server_connection",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com",
        "Authorization": "Bearer {Entra Access Token}"
    },
    "body": {
        "serverId": "OHMNTT69T7XH",
        "guestTenantIds": [
            "8f7aa7ad-8188-4051-aa33-4dfb400c0f55"
        ]
    }
}
```

**Field reference**

| Field | Type | Description |
|----|----|----|
| `Authorization` | `—` | Replace {Entra Access Token} with yours |
| `serverId` | `string - Server ID` | The ID of the server for which access is being revoked |
| `guestTenantIds` | `—` | \<list\<string - UUIDv4 Tenant ID\>\>? Only valid if the caller's tenant owns the server, in which case this is the IDs of the tenants whose guest access will be revoked. If omitted, the caller's tenant must be a guest of the server and the caller's tenant will revoke its own guest access. |

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": {}
}
```

### Errors

### **400 - Invalid tenantId entered.**

The tenant ID may be missing, malformed, unknown, or different from the tenant associated with the authenticated caller.

### **400 - Request was malformed.**

Additional details may be provided in the response, such as a required field being missing.

### **401 - Invalid token.**

You aren't authenticated to call MESS. The token required may be a server token or an Entra token, depending on the endpoint you are calling. Additionally, the app ID required for acquiring the token also depends on the endpoint you are calling. Use the MCEDU client app ID for `server/register` and the admin tooling app ID for the `tooling/` endpoints.

### **403 - Requires admin-level permissions.**

The user doesn't have permission to register a server. One of the following is true:

- The user is neither a teacher nor an admin.
- The user is a teacher, but teachers being allowed to configure servers is disabled in the tenant settings.

### **404 - Resource(s) not found.**

One or more supplied resource identifiers may be incorrect, deleted, or outside the resources visible to the caller tenant.

### **404 - Server(s) not found.**

One or more server IDs may be incorrect, removed, or not visible to the authenticated caller.

### **404 - Tenant-specific server information not found.**

While the resource may exist, you don't have the resource in your tenant. For example, if another tenant owns a server, but you don't have a guest registration in your tenant.

[↑ Back to Table of Contents](#table-of-contents)

### **5 Miscellaneous Endpoints**

### **5.1 GET `/public_keys/encryption`**

### Overview

Clients and servers can call this endpoint to retrieve the current MESS public key used for encrypting sensitive data, such as passwords. This key uses the **RSA 2048 OAEP-SHA256** encryption scheme and ensures that data sent to MESS is securely protected during transmission.

**Tip:**

The `password` field must be encrypted using the public key retrieved from the `public_keys/encryption` endpoint and then base64 encoded.

### Examples

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/public_keys/encryption",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com"
    }
}
```

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": [
        "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxMIvvHaUAHlaEOvwcL3OWocSIcMUuaMA\r\nfjnzV5PutTlV4ZroIoplED1wuCOuOYwojPqBJ67gEl6UXnbyl+QUzwzwmd90IulAqeggQ87BLuma\r\n1iQic2edVHCr15el1CFYeey8Wje1hrlMotUZAq6aZiwLuXmfJuu5iTetTKL1EMmo5045YXSecq1P\r\nqQQlE/wjQ6bYcSP3eP5w9Ja0Oi4c8xvMgoEDpS9rsaXCuaQSmX58iEhRBeCLKS0mQSh1R8zjYCBe\r\nyy2qMdZoiZwMLMuFDTsFqJUUJBATN6pzdmhfUA+ahXEzIWigIIA/2Yk2cAHwoL6h7k/c9eGujUhT\r\n8UQGhQIDAQAB\n-----END PUBLIC KEY-----\n"
    ]
}
```

**Field reference**

| Field  | Type                                | Description |
|--------|-------------------------------------|-------------|
| `body` | `list<string - PEM RSA Public Key>` | Value type. |

### Errors

None

### **5.2 GET `/public_keys/signing`**

### Overview

This endpoint returns the current MESS public key used to verify the digital signatures on MESS-issued server tokens. Clients and servers can use this key to validate the authenticity and integrity of these tokens during the join and host flows.

### Examples

Example request:

``` json
{
    "method": "GET",
    "endpoint": "/public_keys/signing",
    "headers": {
        "Host": "dedicatedserver.minecrafteduservices.com"
    }
}
```

Example 200 response:

``` json
{
    "response_code": "200",
    "headers": {},
    "body": [
        "MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDsFCr3nD8N3TJxJZ7Y4g1Z20Son+fUWTSd2f/XyIil2mGGGx/yjRj6l0ntbROsec8MZoaLsBG0nWm9/WhJcdXvJewbdd+mCyy7WXyYQgJcJPZP3kgBDySZMUnaowlUmR9gxRr+LevCafZKQwb19nwJB0EUt+nQsWBbTe2SuIdCqQIDAQAB"
    ]
}
```

**Field reference**

| Field  | Type                             | Description |
|--------|----------------------------------|-------------|
| `body` | `list<string - MESS Public Key>` | Value type. |

### Errors

None

[↑ Back to Table of Contents](#table-of-contents)
