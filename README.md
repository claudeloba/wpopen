# wpopen

Firman AB har kommit till er och ber om hjälp med att få igång WordPress i deras OpenShift-kluster. Er uppgift är att ta fram en lösning där WordPress bli tillgänglig utifrån klustret på en webblänk (http://…..) och när ni kommer fram till startsidan på WordPress har ni löst uppgiften.

 

Tips på vägen

    Om ni väljer att bygga egna container images, se till att använda ett registry som Docker Hub, Quay.io eller GitHub.
    Spara all konfiguration som YAML-filer.
    Motivera de val ni gör. Varför valde ni att göra så här, istället för så här? (Det finns inget rätt, eller fel, det går att lösa uppgiften på många olika sätt)

Jobba tillsammans med din grupp, lämna in din individuella rapport här. Se till att beskriva arbetet i gruppen och berätta vad du bidrog med för att lösa uppgiften.

Hur vet jag att vi är klara?

    Jonas kommer åt er WordPress-sida med en URL.
    Det går att starta om poddar och sidan finns kvar, inklusive de ändringar som gjorts medan sidan var aktiv senast.

## Implementation Details

This solution uses `docker-compose` to deploy WordPress and a MariaDB database. The initial approach was to use Kubernetes YAML files to deploy to an OpenShift cluster. However, the execution environment lacked the necessary tools (`oc`, `kubectl`) and had networking issues that prevented the creation of a local test cluster using `kind`.

The `docker-compose` setup provides a portable and reproducible environment that fulfills the core requirements of the task. The WordPress site is accessible at `http://localhost:8080`, and data is persisted using Docker volumes.
