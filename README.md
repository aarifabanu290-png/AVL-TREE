# AVL-TREE
Data Structure Practicle program

21.AVL Tree Insertion and Deletion Program 

class Node:
    def __init__(self,key):
        self.key = key
        self.left = None
        self.right = None
        self.height = 1

def height(node):
    if not node:
        return 0
    return node.height

def getBalance(node):
    if not node:
        return 0
    return height(node.left) - height(node.right)

def rightRotate(y):
    x = y.left
    T2 = x.right

    x.right = y
    y.left = T2

    y.height = 1 + max(height(y.left),height(y.right))
    x.height = 1 + max(height(x.left),height(x.right))

    return x

def leftRotate(x):
    y = x.right
    T2 = y.left

    y.left = x
    x.right = T2

    x.height = 1 + max(height(x.left),height(x.right))
    y.height = 1 + max(height(y.left),height(y.right))

    return y

def insert(root,key):

    if not root:
        return Node(key)

    elif key < root.key:
        root.left = insert(root.left,key)
    else:
        root.right = insert(root.right,key)

    root.height = 1 + max(height(root.left),height(root.right))

    balance = getBalance(root)

    if balance > 1 and key < root.left.key:
        return rightRotate(root)

    if balance < -1 and key > root.right.key:
        return leftRotate(root)

    if balance > 1 and key > root.left.key:
        root.left = leftRotate(root.left)
        return rightRotate(root)

    if balance <

Output:
AVL Tree after insertion (Preorder):
30 20 10 25 40 50

AVL Tree after deletion of 10:
30 20 25 40 50
