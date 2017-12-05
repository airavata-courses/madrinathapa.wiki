# Repository URL:
https://github.com/madrinathapa/airavata-sandbox

# Pull Request Number:
https://github.com/apache/airavata-sandbox/pull/23

# Jira Ticket:
https://issues.apache.org/jira/browse/AIRAVATA-2528

# Overview:
 * Restructured the project structured, segregated allocation manager modules from Sharing Registry to Airavata-Sandbox.
 * Updated thrift-gen script for creating models and CPI from thrift files.
 * Added new structures in the thrift module for Request Status, User Allocation Detail, and User Detail entities.
 * Created AllocationManagerServer and AllocationManagerClient files and a MainServer.
 * Updated Allocation_manager_Cpi.thrift files with new methods to check if the logged in user isReviewer or isAdmin. Added methods to get a list of all requests assigned to an admin and also a method for returning list of all the reviews added for a particular request.
 * Implemented isReviewer(), isAdmin() and getUserDetails() method in AllocationManagerServerHandler().

# Commit Hash:
a0725d3f9bc6a782f1b802ed74dafbcb8750f8ff
