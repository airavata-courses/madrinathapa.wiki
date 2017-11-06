# Jira Ticket: 
  https://issues.apache.org/jira/browse/AIRAVATA-2528

# Overview:
 * Created an AllocationManagerServiceHandler to implement the createAllocationRequest method for creating a new allocation request. 
 * Created UserAllocationDetailsRepository to extend AbstractRepository to insert new request record in the user_allocation_details table. 
 * Created AllocationManagerServer class to start the server.
 * Added new methods in the allocation_manager_cpi.thrift file.
 * Implemented new methods added in the allocation_manager_cpi.thrift in AllocationManagerServiceHandler.

# Commit Hash:
https://github.com/madrinathapa/airavata/commit/b4635b9269f5f5319f956aad62b3e6c377dd66a1