`"Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances",
                "cloudwatch:GetMetricData",
                "rds:DescribeDBParameterGroups",
                "s3:ListBucket",
                "cloudwatch:ListMetrics",
                "s3:ListObjects",
                "rds:ModifyDBParameterGroup",
                "s3:AbortMultipartUpload",
                "rds:DownloadDBLogFilePortion",
                "rds:DescribeDBInstances",
                "rds:DescribeDBParameters",
                "s3:DeleteObject",
                "iam:GetRole",
                "rds:CreateDBParameterGroup",
                "iam:GetInstanceProfile",
                "rds:DescribeDBLogFiles",
                "rds:StopDBInstance",
                "cloudwatch:GetMetricStatistics",
                "rds:StartDBInstance",
                "s3:ListMultipartUploadParts",
                "s3:PutObject",
                "s3:GetObject",
                "s3:ListAllMyBuckets",
                "rds:RebootDBInstance",
                "rds:DownloadCompleteDBLogFile",
                "iam:GetRolePolicy"
            ],
            "Resource": "*"
        }
    ]
`