# SM-Modo-Carreira-
re P='/mnt/user-data/outputs/sm-modo-carreira.html' h=open(P,encoding='utf-8').read() def rep(x,y):     global h     assert h.count(x)==1,(x[:90],h.count(x)); h=h.replace(x,y,1)  # ================= G3: names texture, tunnel, names on backs ================= rep("{const c=cvs(64,64),x=c.getContext('2d'),g=x.createRadialGradient(32,32,2,32,32,31);",
