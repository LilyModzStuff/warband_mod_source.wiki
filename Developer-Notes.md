# Presentation operations dump from header_operations 
* start_presentation                        = 900 # (start_presentation, <presentation_id>),
* start_background_presentation             = 901 # (start_background_presentation, <presentation_id>), #can only be used in game menus
* presentation_set_duration                 = 902 # (presentation_set_duration, <duration-in-1/100-seconds>), #there must be an active presentation
* is_presentation_active                    = 903 # (is_presentation_active, <presentation_id),
* create_text_overlay                       = 910 # (create_text_overlay, <destination>, <string_id>), #returns overlay id
* create_mesh_overlay                       = 911 # (create_mesh_overlay, <destination>, <mesh_id>), #returns overlay id
* create_button_overlay                     = 912 # (create_button_overlay, <destination>, <string_id>), #returns overlay id
* create_image_button_overlay               = 913 # (create_image_button_overlay, <destination>, <mesh_id>, <mesh_id>), #returns overlay id. second mesh is the pressed button mesh
* create_slider_overlay                     = 914 # (create_slider_overlay, <destination>, <min_value>, <max_value>), #returns overlay id
* create_progress_overlay                   = 915 # (create_progress_overlay, <destination>, <min_value>, <max_value>), #returns overlay id
* create_combo_button_overlay               = 916 # (create_combo_button_overlay, <destination>), #returns overlay id
* create_text_box_overlay                   = 917 # (create_text_box_overlay, <destination>), #returns overlay id
* create_check_box_overlay                  = 918 # (create_check_box_overlay, <destination>), #returns overlay id
* create_simple_text_box_overlay            = 919 # (create_simple_text_box_overlay, <destination>), #returns overlay id
* overlay_set_text                          = 920 # (overlay_set_text, <overlay_id>, <string_id>),
* overlay_set_color                         = 921 # (overlay_set_color, <overlay_id>, <color>), #color in RGB format like 0xRRGGBB (put hexadecimal values for RR GG and BB parts)
* overlay_set_alpha                         = 922 # (overlay_set_alpha, <overlay_id>, <alpha>), #alpha in A format like 0xAA (put hexadecimal values for AA part)
* overlay_set_hilight_color                 = 923 # (overlay_set_hilight_color, <overlay_id>, <color>), #color in RGB format like 0xRRGGBB (put hexadecimal values for RR GG and BB parts)
* overlay_set_hilight_alpha                 = 924 # (overlay_set_hilight_alpha, <overlay_id>, <alpha>), #alpha in A format like 0xAA (put hexadecimal values for AA part)
* overlay_set_size                          = 925 # (overlay_set_size, <overlay_id>, <position_no>), #position's x and y values are used
* overlay_set_position                      = 926 # (overlay_set_position, <overlay_id>, <position_no>), #position's x and y values are used
* overlay_set_val                           = 927 # (overlay_set_val, <overlay_id>, <value>), #can be used for sliders, combo buttons and check boxes
* overlay_set_boundaries                    = 928 # (overlay_set_boundaries, <overlay_id>, <min_value>, <max_value>),
* overlay_set_area_size                     = 929 # (overlay_set_area_size, <overlay_id>, <position_no>), #position's x and y values are used
* overlay_set_mesh_rotation                 = 930 # (overlay_set_mesh_rotation, <overlay_id>, <position_no>), #position's rotation values are used for rotations around x, y and z axis
* overlay_add_item                          = 931 # (overlay_add_item, <overlay_id>, <string_id>), # adds an item to the combo box
* overlay_animate_to_color                  = 932 # (overlay_animate_to_color, <overlay_id>, <duration-in-1/1000-seconds>, <color>), #alpha value will not be used
* overlay_animate_to_alpha                  = 933 # (overlay_animate_to_alpha, <overlay_id>, <duration-in-1/1000-seconds>, <color>), #only alpha value will be used
* overlay_animate_to_highlight_color        = 934 # (overlay_animate_to_highlight_color, <overlay_id>, <duration-in-1/1000-seconds>, <color>), #alpha value will not be used
* overlay_animate_to_highlight_alpha        = 935 # (overlay_animate_to_highlight_alpha, <overlay_id>, <duration-in-1/1000-seconds>, <color>), #only alpha value will be used
* overlay_animate_to_size                   = 936 # (overlay_animate_to_size, <overlay_id>, <duration-in-1/1000-seconds>, <position_no>), #position's x and y values are used as
* overlay_animate_to_position               = 937 # (overlay_animate_to_position, <overlay_id>, <duration-in-1/1000-seconds>, <position_no>), #position's x and y values are used as
* create_image_button_overlay_with_tableau_material = 938 # (create_image_button_overlay_with_tableau_material, <destination>, <mesh_id>, <tableau_material_id>, <value>), #returns overlay id. value is passed to tableau_material
                                                        # when mesh_id is -1, a default mesh is generated automatically
* create_mesh_overlay_with_tableau_material         = 939 # (create_mesh_overlay_with_tableau_material, <destination>, <mesh_id>, <tableau_material_id>, <value>), #returns overlay id. value is passed to tableau_material
                                                         # when mesh_id is -1, a default mesh is generated automatically
* create_game_button_overlay                = 940 # (create_game_button_overlay, <destination>, <string_id>), #returns overlay id
* create_in_game_button_overlay             = 941 # (create_in_game_button_overlay, <destination>, <string_id>), #returns overlay id
* create_number_box_overlay                 = 942 # (create_number_box_overlay, <destination>, <min_value>, <max_value>), #returns overlay id
* create_listbox_overlay                    = 943 # (create_list_box_overlay, <destination>), #returns overlay id
* create_mesh_overlay_with_item_id          = 944 # (create_mesh_overlay_with_item_id, <destination>, <item_id>), #returns overlay id.
* set_container_overlay                     = 945 # (set_container_overlay, <overlay_id>), #sets the container overlay that new overlays will attach to. give -1 to reset
* overlay_get_position                      = 946 # (overlay_get_position, <destination>, <overlay_id>),
* overlay_set_display                       = 947 # (overlay_set_display, <overlay_id>, <value>), #shows/hides overlay (1 = show, 0 = hide)
* create_combo_label_overlay                = 948 # (create_combo_label_overlay, <destination>), #returns overlay id
* overlay_obtain_focus                      = 949 # (overlay_obtain_focus, <overlay_id>), #works for textboxes only
