## Create new survey
Creates new survey via JSON

*POST* `/surveys`

## Get all surveys
Returns array of every survey as JSON

*GET* `/surveys`

## Get survey by id
Returns single survey by id as JSON

*GET* `/surveys/:id`

## Edit whole survey
Updates entire survey via JSON (eg: redoing all questions)

*PUT* `/surveys/:id`

## Edit partial survey
Partially updates survey via JSON (eg: fixing a typo in a question)

*PATCH* `/surveys/:id` 

## Delete survey
Deletes survey by id

*DELETE* `/surveys/:id` 

## Head get all surveys
Returns header of GET /surveys

*HEAD* `/surveys`

## Head get survey by id
Returns header of GET /surveys/:id

*HEAD* `/surveys/:id`

## Options for survey endpoints

*OPTIONS* `/surveys`