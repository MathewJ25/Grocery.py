# Grocery.py
class Grocery:
    def __init__(self, itemName: str, itemPrice: float, itemQuantity: int):
        self.itemName = itemName
        self.itemPrice = itemPrice
        self.itemQuantity = itemQuantity
        self.amountDue = itemPrice * itemQuantity
    def setItemName(self, newItemName: str):
        self.itemName = newItemName
    def setTotalCost(self, itemPrice: float, itemQuantity: int):
        self.amountDue = itemPrice * itemQuantity 
    def getItemName(self) -> str:
        return self.itemName
    def getTotalCost(self) -> float:
        self.amountDue = self.itemQuantity * self.itemPrice
        return self.amountDue
    def readInput(self):
        self.itemName = input('Enter the name of the item you are purchasing: ')
        self.itemQuantity, self.itemPrice = map(float, input('Enter the quantity and price separated by a space: ').split())
        self.itemQuantity = int(self.itemQuantity)
    def writeOutput(self):
        print(f'You are purchasing {self.itemQuantity} {self.itemName}(s) at {self.itemPrice} each.')
    def main_Grocery(self):
        self.readInput()
        self.writeOutput()
        print(f'Total cost: {self.getTotalCost()}')

g = Grocery("Default", 0.0, 0)
g.main_Grocery()
