# Remove-Leading-Zeros-from-an-IP-Address
import re
ip = "216.08.094.196"
string = re.sub(r'\.[0]*', '.', ip)
print(string)

OUTPUT:
216.8.94.196
