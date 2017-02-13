*  Container Managed Transaction (CMT) vs Bean Managed Transaction (BMT)

The main difference between BMT and CMT is:

    BMT means the Bean manages the transaction.
    CMT means the container manages transactions.



    A Bean Managed Transaction cannot be shared with other Beans that use BMT.
    A Container Managed Transaction can join the transactions opened by Beans that make use of a BMT.
