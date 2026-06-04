GUI Application:

The GUI is used for user interface to control the drone. GUI includes the following features:
- Taking off and landing
- Controlling to different places
- Real time data collections 

# 
def is_valid_port(port: str) -> bool
- Checks if user is entering the correct format port string and blocks incorrect ones.

# 
class HistoryLineEdit(QComboBox)
- Changes the history of the port using the methods shown below. 
     - def set_empty_state(self): Empty previous port histories
     - def update_items(self, items): Updates the port and uses set_empty_state(self) to clear previous history the current port changes
     - def load_history(self): Pull the data and updates it using update_items(self, items)
     - def save_history(self): 
     - def text(self):

#
class TC_Drone_App(QMainWindow)
- def __init__(self): Creates a window that allows user tocontrol the drone & battery status
     - e.g. connect & disconnect the drone
     - move the drone is all directions
     - presents battery status

     #
     class StreamToTextBox:

          #
           def __init__(self, text_edit)

          #
          def write(self, text):

          #
          def flush(self):

    #
    async def update_battery(self):

          #
          async def takeoff_land_toggle(self):

    #
    async def run_checks_on_connect(self):



          
