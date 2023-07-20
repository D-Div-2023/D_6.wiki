# Virtual Implementation (3D Modelling)
![image](https://github.com/D-Div-2023/D_6/assets/131358369/bc3ec8ed-7592-4ab4-af3c-2f2cf07ecc31)

# Circuit Diagram
<img src="https://github.com/D-Div-2023/D_6/assets/131358369/587eee0e-b067-472b-9faf-473f8d41b7c5" height=700px width=800px/>

# Mass Calculation
Total mass=mass of threaded rod + mass of another motor + mass of aluminium rod*2 + Mass of brush + other mass of some basic materials
Mass of threaded rod(m1):

m1=stainless rod(threaded)

=>m1=v x s

v=pi*r^2*h

v=pi*(0.004*0.004)*0.3

=>v=0.000015m^3

m1=v x rho

m1=110g x 2=220g

=>m1=0.22kg

m2=Mass of stepper motor:

m2=250g x 1=250g

=>m2=0.25kg

m3=mass of aluminium rod:

m3=200g=0.2kg

=>m3=0.4kg

m4=Mass of brush=100gm=0.1kg

m5=mass of other materials

m5=1kg

Total Mass=m1+m2+m3+m4+m5=2.17kg

# FORCE

f=mui*(m)*g   
    [ mui=co efficient of friction, between steel(motor shaft) and threaded rod ]
            
f=0.3*(2.17)*9.81

=>f=6.38 N

# Torque Calculation
T=f x r

=>T=2.71*0.004

=>T=0.02554kg-m

=>T=2.554kg-cm

fos=1.5

=>T=3.83 kg-cm

As we need precise control over the movement it is advised to use a stepper motor of 3.83 kg-cm torque or more.



# Adaptor Calculations

p=w*t

p=1.8*3.83

=>p=6.894W

v=P/I

=>v=6.26

fos=1.5

=>v=9.4v

So we need a 12V adaptor with 1A current rating for Each motor and for arduino 5V 1A adaptor
