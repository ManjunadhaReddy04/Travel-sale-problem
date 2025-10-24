
Task 13: Branch and Bound – Traveling Salesman Problem
Aim:
	Create to C program to implement Traveling Salesman Problem using Branch and Bound algorithm.

Algorithm:

Step1. Input the first node as root. Identify the root, if there is still a node to expand then do the 
branching if there is no more node (empty) then the search is done. 
Step2.	From the branch, choose the node (i) with the minimum cost. If exist several nodes with the same cost, then choose arbitrarily. 
Step3. Identify the node (i), 
Step 3.1 If the (i) is the solution –no more queue node– then stop the search, 
Step 3.2 If the (i) is not the solution, then do the branching and choose the node (i) with the minimum cost. If exist several nodes with the same cost, then choose arbitrarily. 
Step 4. Back to step 3.
