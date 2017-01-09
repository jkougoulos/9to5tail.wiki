
    #Detect network / port scanning
    R,10:UFW BLOCK.*SRC=([0-9\.]+) DST=([0-9\.]+)
    I:UFW BLOCK
    #Detect ssh bruteforce
    R,5:sshd.*Failed password.*from ([0-9\.]+)
    I:sshd.*Failed password
