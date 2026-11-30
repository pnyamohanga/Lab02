## LAB02

## Q1 State is a secret. Name three secrets that end up in the Terraform state file of this lab and explain why Terraform has to store them. List the protections the state bucket has, and say what the S3 lock object (use_lockfile) prevents.?
Terraform records what it built in a state file, including generated passwords, the internal token and the certificate authority's private keys all treated as valuable secrets, However, terraform has to store them to guarantee secure processing because they in clear text. In a scenario where collaboration of teams is required, a state file sitting in one person’s machine becomes a limitation. This is why Terraform supports remote backends, a remote backend stores Terraform state in a shared remote location instead of relying solely on a local state file. In this lab02, Amazon S3 is the option for this. Using S3 as a backend provide advantages such as but not limited to: (cernja, 2026)
State locking: Supported backends can prevent conflicting Terraform operations.
Encryption: State data can be encrypted at rest.
Versioning: When enabled on the S3 bucket, previous object versions can help recover from accidental changes.

## Q2 What makes a subnet private? Point to the lines in network.tf that make public_a public and private_a private. What would happen to the private services if someone added a route to the internet gateway to the private route table? Why does the lab use a NAT instance, and what are the cost and security tradeoffs against a NAT gateway and against interface endpoints?
A subnet is considered private because there is NO route to the internet gateway. The only way out is the NAT instance (AWSubnets). Adding a route in the internet gateway to the private subnet route table would inadvertently expose private services to the public access, the lab uses a NAT instance for network address translation to map private source addresses so that responses can return to the correct private resources, the cost and security trade-offs against a NAT gateway and against interface endpoints; a NAT instance provides outbound internet connectivity to private services at potentially lower cost than a managed NAT Gateway in a small, low-traffic environment. However, it requires manual maintenance, security hardening, and availability management. A NAT Gateway offers better scalability, availability, and reduced administration but introduces hourly and data processing charges. Interface endpoints provide a more secure private connection to supported AWS services without requiring internet access or NAT, but they also incur hourly and data processing charges and provides  restricted internet access (AWSGateway Endpoints).

## Q3 Two firewalls Rule 105 in the public network ACL denies port 8443 after rule 100 allows your address, and rule 120 allows ephemeral ports. Explain why the deny is still needed, why the ACL needs reply rules and the security group does not, and give one thing each firewall can do that the other cannot?
The deny ACL is needed to block any access attempt to the admin console, Without Rule 105, Rule 120 would allow any source to access destination ports 1024–65535, including port 8443. This is why Rule 105 is particularly important: it prevents the broad ephemeral-port allowance from accidentally permitting unauthorized access to the web console. ACL are stateless whereas security groups are stateful. ACLs have explicit deny while security groups allow only what is needed (AWSecurity GroupsACLs).

## Q4 One server, one role. Each microservice now has its own server and its own IAM role. What risk does this remove compared with several services sharing one role? Open svc-onboarding.json.tftpl and name the condition that stops the onboarding service from attaching AdministratorAccess, and one way a service that can create users might still escalate if the policy were careless.
One server, one role removes the risk of “implicit trust” allowing an attacker to move freely through other microservices  If one service is breached (Ehrman, 2026). The condition CreateAndTagNimbusUsersOnly stops the onboarding service from attaching AdministratorAccess, one way a service that can create users might escalate is creating users outside the nimbus users’ group whom the role policy will not apply if there is no guardrail to only AddToNimbusGroupsOnly policy.
## Q5 Layers between services. A request to a private service must pass the network rules, mutual TLS, the internal token and the admin JWT. For each of the four, name one attack it stops and one it does not. Why do the certificates in this lab live only 72 hours?
The private service uses four independent security layers. A request must pass all four before it is authorized. The purpose is defense in depth: compromising one layer should not automatically give an attacker access to the service.
1. Network rules (Security Groups and NACLs)
Purpose: Restrict which network sources can reach the private service and on which ports.
- Stops
   Unauthorized external connections attempting to reach the service directly when they are outside the permitted network paths.
- Does not stop
   An attacker who has already compromised an authorized host or container and can connect from an allowed network.
2. Mutual TLS (mTLS)
Purpose: Authenticate both the client and server using digital certificates.
Unlike ordinary TLS, where the client primarily verifies the server, mTLS requires the client to present a trusted certificate too.
- Stops
   Unauthorized clients without a trusted client certificate from establishing an authenticated connection.
- Does not stop
   An attacker who steals a valid client certificate and its private key.
3. Internal service token
Purpose: Authenticate and authorize communication between internal services.
The internal token acts as an additional application-level credential.
- Stops
   An unauthorized internal service or process that has network access but does not possess the required token.
- Does not stop
   An attacker who steals a valid token from a compromised container or application.
4. Administrator JWT
Purpose: Authenticate and authorize privileged administrative operations.
A JSON Web Token (JWT) can contain identity, roles, permissions and expiration information.
- Stops
   Ordinary users or unauthenticated callers attempting to execute administrative operations without the required administrator privileges.
- Does not stop
   An attacker who steals a valid administrator JWT or compromises an administrator's authenticated session.
5. Why do the certificates expire after only 72 hours?
Short-lived certificate strategy, the lab uses 72-hour certificates to reduce the period during which a compromised certificate can be abused.
With a certificate valid for one year, the attacker could potentially impersonate that service for a long period. With a 72-hour certificate, the exposure window is significantly reduced.

## Q6 (explore). Where should secrets live? Compare SSM Parameter Store SecureString, AWS Secrets Manager and HashiCorp Vault for rotation, cost, auditing and access control. Then explain why secrets generated by Terraform are still exposed through the state file, and two ways to avoid that.
The Three Tools
1. SSM Parameter Store
The simplest option. A key-value store baked into AWS with native IAM integration.

    aws ssm put-parameter \
      --name "/prod/myapp/db-password" \
      --value "s3cureP@ssw0rd!" \
      --type SecureString \
      --key-id "alias/myapp-key
The hierarchical naming (/prod/myapp/db-password) maps directly to IAM policies grant access to /prod/myapp/* without exposing /prod/billing/*.

2. AWS Secrets Manager
The killer feature is built-in automatic rotation via Lambda, plus first-class RDS/Redshift/Document DB support.
The rotation flow: a Lambda creates a new credential, sets it as pending, tests it, then promotes it to current. If any step fails, the current secret stays untouched.
Use when: Database credentials needing auto-rotation, versioned secrets, cross-account sharing. $0.40/secret/month

3. HashiCorp Vault
Vault isn't just a secrets store  it's a secrets engine. It generates short-lived, on-demand credentials for databases, cloud providers, PKI, and SSH.

      *Get a dynamic credential (valid for 1 hour)*
      vault read database/creds/myapp-readonly
   
Every call creates a brand-new database user with a unique password. When the TTL expires, Vault revokes it automatically. No rotation needed credentials are ephemeral by design. Suitable when using Multi-cloud environments, dynamic credentials, PKI management, encryption-as-a-service. The tradeoff is operational complexity.
Common pitfalls, terraform state store plaintext secrets aws_secretsmanager_secret_version stores values in plaintext in state, Best approach is to Encrypt the state backend (S3 + KMS).

## Q7. Anatomy of a JWT. Using the token you decoded in H3, name the three parts of a JWT, say which of them is encrypted, and list the checks verify_jwt makes. For two of those checks, describe the attack or mistake it prevents.

## Q8 (explore). The limits of a bearer token. A JWT stays valid until it expires, even if the admin has left. Explain the revocation problem and how the 30 minute lifetime reduces it. Compare the USER_PASSWORD_AUTH flow used here with the OAuth 2.0 authorization code flow with PKCE and the Cognito hosted UI, and say which you would use in production and why.

