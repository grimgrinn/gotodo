users
=====================================
id              SERIAL
version         BIGINT
full_name       VARCHAR(100) NOT NULL
phone_number    VARCHAR(15) 


tasks
=====================================
id              SERIAL
version         BIGINT
title           VARCHAR(100) NOT NULL
description     VARCHAR(1000)
completed       BOOLEAN NOT NULL
created_at      TIMESTAMPTZ NOT NULL
completed_at    TIMESTAMPTZ
author_user_id  INTEGER