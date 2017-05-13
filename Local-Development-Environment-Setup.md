### For Mac Users
1. ​Install Homebrew: `​/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. ​Install latest version of Java with JDK

3. ​Using Homebrew, intstall Maven: `brew install maven`

4. ​Download NetBeans IDE

5. ​In Terminal, switch to the directory where you want to store NetBeans projects: `cd /Users/username/NetBeansProjects`

6. Clone the Puyallup Family History Center repo: `git clone https://github.com/PuyallupStakeFamilyHistoryCenter/familyhistoryservice.git`

7. ​Copy over necessary files that are excluded from repo _(common.properties, keystore)_.

8. In Terminal switch to the _familyhistoryservice_ directory and run the following command to build the app: `mvn process-classes exec:exec -Dexec.args="-classpath %classpath org.puyallupfamilyhistorycenter.service.FamilyHistoryCacheServlet" -Dexec.executable=java`

9. ​Open NetBeans IDE and add familyhistoryservice as a project. Then run it through NetBeans to start the local server.

10. ​To ensure the app is working correctly, navigate to these URL's in your browser: 
* http://localhost:8080/presenter
* http://localhost:8080/controller
* http://localhost:8080/display
* https://localhost:8443/kiosk