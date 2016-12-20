You might want to uninstall Suitcase completely if you are switching to Suitcase's successor, [Suitcase Interim](https://github.com/isubit/suitcase_interim). Here's how.

1. Disable the suitcase theme and suitcase_config module
1. Uninstall the suitcase_config module
1. Completely delete the suitcase theme and suitcase_config module from your site repository
1. Delete these variables from your site's variables table
   * suitcase_config_background_color
   * suitcase_config_blackbar_display
   * suitcase_config_footer_color
   * suitcase_config_header_border_color
   * suitcase_config_header_color
   * suitcase_config_isu_nameplate_display
   * suitcase_config_levels_to_show
   * suitcase_config_level_1_url
   * suitcase_config_level_2
   * suitcase_config_level_3
   * suitcase_config_level_that_is_site_name
   * suitcase_config_primary_text_color
   * suitcase_config_secondary_text_color
   * dept_url
   * header_type
   * levels_to_show
   * level_1_url
   * level_2
   * level_3
   * level_that_is_site_name
   * site_wordmark
   * site_wordmark_fid
   * theme_suitcase_interim_settings
   * theme_suitcase_settings

You can delete the above variables quickly with the following drush commands:

    drush -y vdel suitcase_config_background_color
    drush -y vdel suitcase_config_blackbar_display
    drush -y vdel suitcase_config_footer_color
    drush -y vdel suitcase_config_header_border_color
    drush -y vdel suitcase_config_header_color
    drush -y vdel suitcase_config_isu_nameplate_display
    drush -y vdel suitcase_config_levels_to_show
    drush -y vdel suitcase_config_level_1_url
    drush -y vdel suitcase_config_level_2
    drush -y vdel suitcase_config_level_3
    drush -y vdel suitcase_config_level_that_is_site_name
    drush -y vdel suitcase_config_primary_text_color
    drush -y vdel suitcase_config_secondary_text_color
    drush -y vdel dept_url
    drush -y vdel header_type
    drush -y vdel levels_to_show
    drush -y vdel level_1_url
    drush -y vdel level_2
    drush -y vdel level_3
    drush -y vdel level_that_is_site_name
    drush -y vdel site_wordmark
    drush -y vdel site_wordmark_fid
    drush -y vdel theme_suitcase_interim_settings
    drush -y vdel theme_suitcase_settings