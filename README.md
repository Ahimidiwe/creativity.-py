# creativity.-py
import time.sys
from colorama import Fore, Style, init
init()
colors = [Fore. RED, Fore. Blue, Fore. WHITE, Fore. MAGENTA, Fore. CYAN,Fore. YELLOW] 
try:
while True:
  for i in range(1,9):
    for color in colors:
      print(color + "*" *(i*i)) 
      time.sleep(0.2)
exceptkeyboardInterrupt:
  sys. exit
      
