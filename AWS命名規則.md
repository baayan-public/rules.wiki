# AWSリソースの命名規則

AWSリソース      | 命名規則                          | 備考
--------------- | --------------------------------- | --------------------------
VPC             | {sysname}-{env}-vpc               |  
Subnet          | {sysname}-{env}-{nlayer}-subnetXX | XXは連番、AZ毎に分ける
RouteTable      | {sysname}-{env}-{nlayer}-rtb      | NatGawatayをAZ毎に分ける場合はprotectedのみ連番を付与
InternetGateway | {sysname}-{env}-igw               |  
ELB             | {sysname}-{env}-alb/clb           | インターナルなELBを作成する場合、役割毎に分ける場合はその部分も考慮
TargetGroup     | {sysname}-{env}-tg                | 同上
EC2             | {sysname}-{env}-{type}XX          |  
IAMRole         | {sysname}-{env}-{type}-role       |  
SecurityGroup   | {sysname}-{env}-{type}-sg         |  
RDS             | {sysname}-{env}-rds               |  
S3              | {sysname}-{env}-{use}-{AccountID} | S3のリソースは全体で一意にする必要があるためAWSのアカウント番号を付与
## 各変数の意味
項目   |例                       |意味     
-------|----------------------- |-
sysname|xxsystem                |システムで一意となる識別子
env    |prod/stg/dev            |本番、検証、開発など
nlayer |public/protected/private|パブリック、プロテクト、プライベートなど
type   |app/bastion/mail        |アプリケーションサーバー、踏み台サーバー、メールサーバーなど
use    |log/contents            |ログ保管用、静的コンテンツ配信用など

参考：
[Classmethod:弊社で使っているAWSリソースの命名規則を紹介します](https://dev.classmethod.jp/articles/aws-name-rule/)