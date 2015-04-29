'''R
trylog0=function(Var){
	tau1=Var[1]
	tau1=tau2
	tau3=Var[3]
	return(5*tau1^2+(tau2-2)^2+tau3^2)
	
	
}
optim(par=c(0.5,0.5,0.5),trylog0)


getout=function(tau1,tau2,tau3){

	out=5*tau1^2+(tau2-2)^2+tau3^2
return(out)
}

trylog=function(Var){
	tau1=Var[1]
	tau3=Var[2]
	tau2=tau1
getout(tau1,tau2,tau3)
}
optim(par=c(0.5,0.5),trylog)



getout2=function(tau1,tau2){
	out=5*tau1^2+(tau1-2)^2+tau2^2
return(out)
}

trylog2=function(Var){
	tau1=Var[1]
tau2=Var[2]
getout2(tau1,tau2)
}
optim(par=c(0.5,0.5),trylog2)
'''