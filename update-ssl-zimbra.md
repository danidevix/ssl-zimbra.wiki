### 1. Step 1: We shall create two files as below.

**commercial_ca.crt** (includes root certificate and two intermediate certificates)

**commercial.crt** (includes main certificate, root certificate and two intermediate certificates)

### 2.  Step 2: Login to Zimbra server, move to directory /opt/zimbra/ssl/zimbra/commercial and create two files as below.

root@mail:~# _cd /opt/zimbra/ssl/zimbra/commercial/_

root@mail:/opt/zimbra/ssl/zimbra/commercial# _touch commercial_ca.crt_

root@mail:/opt/zimbra/ssl/zimbra/commercial# _touch commercial.crt_

### 3. Step 3: Provide ownership to Zimbra.

root@mail:/opt/zimbra/ssl/zimbra/commercial# _chown zimbra:zimbra commercial_ca.crt_

root@mail:/opt/zimbra/ssl/zimbra/commercial# _chown zimbra:zimbra commercial.crt_

root@mail:/opt/zimbra/ssl/zimbra/commercial# _chown zimbra:zimbra commercial.key_



### 4. Step 4: Add the certificates into respective files as mentioned above.


root@mail:/opt/zimbra/ssl/zimbra/commercial# _nano commercial_ca.crt_

root@mail:/opt/zimbra/ssl/zimbra/commercial# _nano commercial.crt_

root@mail:/opt/zimbra/ssl/zimbra/commercial# _nano commercial.key_



### 5. Step 5: Execute below command as Zimbra user to verify the certificate.

zimbra@mail:~/ssl/zimbra/commercial$ _/opt/zimbra/bin/zmcertmgr verifycrt comm /opt/zimbra/ssl/zimbra/commercial/commercial.key /opt/zimbra/ssl/zimbra/commercial/commercial.crt /opt/zimbra/ssl/zimbra/commercial/commercial_ca.crt_

--The output of this command shall look like below.--

Verifying /opt/zimbra/ssl/zimbra/commercial/commercial.crt against /opt/zimbra/ssl/zimbra/commercial/commercial.key

Certificate /opt/zimbra/ssl/zimbra/commercial/commercial.crt and private key /opt/zimbra/ssl/zimbra/commercial/commercial.key match.

Verifying /opt/zimbra/ssl/zimbra/commercial/commercial.crt against /opt/zimbra/ssl/zimbra/commercial/commercial_ca.crt

Valid certificate chain: /opt/zimbra/ssl/zimbra/commercial/commercial.crt: OK

====================


### 6. Step 6: Install the certificate.

zimbra@mail:~/ssl/zimbra/commercial$ _/opt/zimbra/bin/zmcertmgr deploycrt comm /opt/zimbra/ssl/zimbra/commercial/commercial.crt /opt/zimbra/ssl/zimbra/commercial/commercial_ca.crt_

--The output of this command shall look like below.--

panjang dan banyak pokoknya. :)

### 7. Step 7: Restart Zimbra service to take effect the changes.

zimbra@mail:~$ _zmcontrol restart_


source : https://tweenpath.net/install-sectigo-domain-validation-ssl-certificate-zimbra/