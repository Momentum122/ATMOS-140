# ATMOS-140 
A modular 3D printed , high airflow , air purifier inspired by the Nukit Tempest Project . This unit pairs **6 140mm static -pressure PWM fans** with **dual 20x20" MERV 13 filters** and an external speed controller to deliver quiet filtration for bedrooms up to ~350-600 sq. ft. . 

Check the interactive 3d Model at https://cad.onshape.com/documents/8871141fda0c251da93003ac/w/43ff5be8c02e848693c21e4e/e/8befa0dd485bbac0d6d3a9c0?renderMode=0&uiState=6b368ed09e4f43062dc634fe

<img width="779" height="749" alt="image" src="https://github.com/user-attachments/assets/d8844872-a161-4889-86ef-18f735b77e62" />

## Key specifications 
- **Filtration** : 2x '20x20"' MERV 13 HVAC Filters 
- **Fans** : 6x Arctic P14 Pro PST 140mm PWM fans ( 2 sides with 3 fans on each side
- **Speed Control** : External ZORBES 4-pin 12V PWM Fan controller
- **Power Input** : 12V DC ,3A (~2.1A max draw at 100% speed)
- **Body**: 12 piece split 3D printed frame

## Repository Structure 
- CAD
  -Individual Files
  -Complete File.step
- Documents
 - Assembly-guide.md
 - BOM.csv
- Media
  
- README.md

## CIRCUIT DIAGRAM

<img width="2048" height="2048" alt="image" src="https://github.com/user-attachments/assets/dfd1019e-c860-4ef9-9af4-1c543c6e9211" />


## MATERIALS
- 6x ARCTIC P14 PRO PST 140mm PWM Fan
- 1x ZORBES 4-pin 12V PWN Fan Controller
- 1x LTRONIX   12V 3A DC Power Adapter
- 2x 20 × 20" MERV 13 Pleated Filter
- 12x Piece case (3d Printed)
- 12x Support Legs (20x20x20mm 3d Printed) (optional)
- 20x Joint Plates (40x15x4mm 3d Printed)
- 4x L shape Joint ( 3d printed)
- 1x Velcro strap
- 48x 4.4mm Screws
- 1x EDPM Foam gasket Tape
- 2x Pre Filter (optional)

# Bill of material(BOM) 

| Item | Component Name | Qty | Unit Price (INR) | Total Price (INR) | Source / Link | Notes |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| 1 | ARCTIC P14 Pro PST 140mm PWM Fan (5-Pack) | 1 | ₹4,425 | ₹4,425 | [Amazon.in](https://www.amazon.in/gp/product/B0DPX94PSL?smid=AJ6SIZC8YQDZX&psc=1) | 5 fans (Bank A + 2 of Bank B) |
| 2 | ARCTIC P14 Pro PST 140mm PWM Fan (Single) | 1 | ₹989 | ₹989 | [Amazon.in](https://www.amazon.in/gp/product/B0DPX4T9TK?smid=AJ6SIZC8YQDZX&psc=1) | 1 fan to complete the 6-fan setup |
| 3 | 500x500x150mm MERV 13 Air filter | 2 | ₹2,250 (excluding delivery and Taxes) | ₹4,500 | https://adityafilter.com/  | 1 for each side |
| 4 | ZORBES 4-Pin 12V PWM Fan Controller (6-Port) | 1 | ₹564 | ₹564 | [Amazon.in](https://www.amazon.in/ZORBES%C2%AE-Controller-Supported-Adapter-Powered/dp/B0FMF9QHBL?source=ps-sl-shoppingads-lpcontext&psc=1&smid=A3S55Z3ML7GNN5) | External speed control dial for both 3-fan PWM banks |
| 5 | LTRONIX 12V 3A SMPS Power Adapter (36W) | 1 | ₹476 | ₹476 | [Amazon.in](https://www.amazon.in/LTRONIX-Adapter-Striplight-Compatible-Devices/dp/B0G25RTZ1P?source=ps-sl-shoppingads-lpcontext&psc=1&smid=A3RVXALZCOKL5Y) | 5.5x2.5mm DC barrel plug power supply |
| 6 | M4 Countersunk Bolt(25Pcs) | 3 | ₹138.00  | ₹414 | [robu.in](https://robu.in/product/easymech-ss-304-csk-countersunk-philips-head-m4-x-12-mm-bolt-25-pcs/) | Fans ship with screws so no need buy those  |
| 7 | M4 MS Nyloc Nut (25Pcs) | 3 | ₹49.00  | ₹147.00 | [robu.in](https://robu.in/product/easymech-m4-ms-nyloc-nut-25pcs/) | |
| 8 | Foam Gasket Tape | 1 | ₹215 | ₹215 | [amazon.in](https://www.amazon.in/Bapna-Single-Sided-Gasket-length/dp/B076Z25N5S?source=ps-sl-shoppingads-lpcontext&psc=1&smid=A3OK7ZZ7CY6Q00) | To seal the Gaps |
| 9 | Velcro Tape | 1 | ₹185 | ₹185 | [amazon.in](https://www.amazon.in/Aplinova-Velcro-Tape-Buckles-Management/dp/B0G5YDBP59?source=ps-sl-shoppingads-lpcontext&psc=1&smid=A2N368LGD54PBY)
| 10 | 3D Printed Parts | 48 | - | ₹8086.00 | [robu.in](https://robu.in/product/3d-printing-service1/) | Will be most likely less on printing legion |
| 11 | Pre Filter | 1 | ₹790 | ₹790 | [amazon.in](https://www.amazon.in/Filter-66%C3%9751%C3%970-5cm-Washable-Reusable-Samsung/dp/B0HDLRQRFD?source=ps-sl-shoppingads-lpcontext) | Recommend to increase life of the main filter |
| | **SUBTOTAL** | | | **₹20721** | | Estimated total build cost (~$222.85 USD at ~92.98 INR/USD) |
| | **LESS $200 USD DEDUCTION** | | | **-18596.11** | | Deducting $200 USD (~₹18,596.11 at ~92.98 INR/USD) from total (Forge grant) |
| | **REMAINING COST** | | | **₹2124** | | Paid using Forge's direct project grant (~$15.11 USD) |

# ASSEMBLY
- Full build instructions on https://github.com/Momentum122/ATMOS-140/blob/main/Documents/Assembly-Guide.md

# ACKNOWLEDGEMENTS 
- Built for Forge Hackclub.
- Inspired by https://cybernightmarket.com/products/the-nukit-tempest-pro-pc-fan-air-purifier-kit-international
- Funded and built by the support of Forge Hackclub .

Questions , Issues and complaints are accepted . If you have any contact me on my email. 
EmaiL :- mandeepswami2010@gmail.com
