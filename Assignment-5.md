# Jira Ticket: 
  https://issues.apache.org/jira/browse/AIRAVATA-2528

# Overview:
 * Created an AllocationManagerServiceHandler to implement the createAllocationRequest method for creating a new allocation request. 
 * Created UserAllocationDetailsRepository to extend AbstractRepository to insert new request record in the user_allocation_details table. 
 * Created AllocationManagerServer class to start the server.
 * Added new methods in the allocation_manager_cpi.thrift file.
 * Implemented new methods added in the allocation_manager_cpi.thrift in AllocationManagerServiceHandler.