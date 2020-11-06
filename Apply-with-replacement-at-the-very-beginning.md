

////////////////////////////////////////////////////////////////////////

  // apply with_replacement corruption
  // if(apply_with_replacement_corruption) {
  //   std::cout << "\napply_with_replacement_corruption to the train_data" << std::endl;

  //   // 1) get number of users and hashtable containing rated items for all users
    
  //   unordered_map<size_t,unordered_map<size_t, double>> user_rated_items_ = 
  //     train_data.get_feature_pair_label_hashtable(0,1);

  //   size_t num_users_ = train_data.feature_group_total_dimension(0);
  //   std::cout << "num_users: " << num_users_ << std::endl;

  //   // 2) repeat for x random users

  //   int num_selected_users_ = 2;
  //   std::cout << "num_selected_users_: "<< num_selected_users_ <<std::endl;
  //   std::cout << std::string(50, '-') << "\n";

  //   // new instances (interactions) to be added to the original URM
  //   std::vector<Instance> new_instances_;
  //   int index = 0; // to increment ids for new users

  //   for (size_t idx = 1; idx < num_selected_users_; ++idx) {

  //     // 2.1) sample random user u among all possible users
  //     int user_idx = rand() % num_users_ - 1;  
  //     std::cout << "user_idx: " << user_idx << std::endl;

  //     // 2.2) get interactions for user user_idx
  //     auto it = user_rated_items_.find(user_idx);  // iterator (key/value, first/second)
  //     CHECK(it != user_rated_items_.end()); // iterator one past the end 
  //     auto& item_set = it->second; // value in the map

  //     std::cout << "The original item_set. Size: " << item_set.size() << "\n";
  //     for (auto it = item_set.begin(); it != item_set.end(); ++it ){
  //       std::cout << " " << it->first;
  //     }
  //     std::cout << std::endl;
  
  //     // 2.3) obtain the corrupted_item_set for user u using without_replacement corruption 
  //     // => it selects a random interaction and removes it

  //     unordered_map<size_t, double> corrupted_item_set = 
  //           model_->get_corrupted_input_without_replacement(user_idx, item_set);

  //     std::cout << "\nThe corrupted_item_set. Size: " << corrupted_item_set.size() << "\n";
  //     // for (auto it = corrupted_item_set.begin(); it != corrupted_item_set.end(); ++it ){
  //     //   std::cout << " " << it->first; 
  //     // }
  //     // std::cout << std::endl;

  //     // 2.4) assign the each item in the corrupted_item_set to a new user, and append it to the train_data.

  //     // for each item in corrupted_item_set: create an Instance and append it to train_data
  //     // create an interaction for each item in the item_set for user uid having rating equals 1
      
  //     // get train_data data_info_
  //     std::shared_ptr<DataInfo> data_info_ = train_data.get_data_info();

  //     // dataset info so far
  //     std::cout << "data_info_->feature_group_infos_[0]" << data_info_->feature_group_infos_[0] << std::endl;
  //     std::cout << "data_info_->feature_group_infos_[1]" << data_info_->feature_group_infos_[1] << std::endl;
  //     std::cout <<"\n";
  //     // data_info_->feature_group_infos_[0]{type : SPARSE_BINARY}, {size: 944}
  //     // data_info_->feature_group_infos_[1]{type : SPARSE_BINARY}, {size: 1683}

  //     // for each item in corrupted_item_set create a new interaction having rating 1
  //     for (auto it = corrupted_item_set.begin(); it != corrupted_item_set.end(); ++it ){
  //       std::cout << "item ID: " << it->first << std::endl; 

  //       // Each item will be an interaction for the new user.
  //       // Each interaction is an instance
  //       Instance ins; 
  //       ins.add_feat_group(data_info_->feature_group_infos_[0], std::to_string(num_users_ + index)); // user ID
  //       ins.add_feat_group(data_info_->feature_group_infos_[1], std::to_string(it->first));  // item ID
  //       ins.set_label(1.0); // double rating 
        
  //       std::cout << ins << std::endl << std::endl;

  //       // append new instance
  //       new_instances_.push_back(ins);
  //     }

  //     std::cout << std::string(50, '-') << "\n";
      
  //     // increment user_id for next new user 
  //     index++;

  //   }

  //   std::cout << "new_instances_.size(): " << new_instances_.size() << std::endl;
    
  //   // 3) append new_instances_ to train_data instances
  //   train_data.append_new_instances(new_instances_);
      
  //   //.insert(train_data.instances_.end(), new_instances_.begin(), new_instances_.end());
    
  //   // a.insert(a.end(), b.begin(), b.end());
  // } 

  ////////////////////////////////////////////////////////////////////////