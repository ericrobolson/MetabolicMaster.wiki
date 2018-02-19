Routes:
### get '/:user_id/:year/:month/:day'
Get the weight for a user on that day.

# put '/:user_id/:year/:month/:day/:weight'
Enter the weight for a user on a given day. Overrides existing entry for that day.

get 'weekly_goal_delta/:user_id'
put 'weekly_goal_delta/:user_id/:target_delta_in_pounds'
get 'weight_delta/:user_id/:num_days'
