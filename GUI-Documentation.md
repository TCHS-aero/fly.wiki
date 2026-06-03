GUI Application:

The GUI is used for user interface to control the drone. GUI includes the following features:

# 
from fly.core.dataManager import

#
from PyQt6.QtWidgets import

# 
from PyQt6.QtGui import QIcon, QAction
from PyQt6.QtCore import Qt
from qasync import asyncSlot, QEventLoop


#
def is_valid_port(port: str) -> bool

#
class HistoryLineEdit(QComboBox)

     #
      def __init__(self, max_history=5, parent=None)


     #
     def set_empty_state(self):

     # 
     def update_items(self, items)

     # 
     def load_history(self)

     # 
     def save_history(self):

     # 
     def text(self):

#
class TC_Drone_App(QMainWindow)

     #
     def __init__(self)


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



          
