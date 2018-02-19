Routes:
### get '/:user_id/:year/:month/:day'
Get the weight for a user on that day.

### put '/:user_id/:year/:month/:day/:weight'
Enter the weight for a user on a given day. Overrides existing entry for that day.

### get 'weekly_goal_delta/:user_id'
Get the weekly weight change for a user. 

### put 'weekly_goal_delta/:user_id/:target_delta_in_pounds'
Enter the target weight change for a user.

### get 'weight_delta/:user_id/:num_days'
Get the average change in weight per day over the last number of days. 