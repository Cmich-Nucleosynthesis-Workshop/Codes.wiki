For the r-process calculations, the following parameters need to be used in the run.rsp file\

--t9_0 10 \
--rho_0 1.e6 \
--tau 0.1 \
--network_xml /input_directory/data_pub/my_net.xml \
--iterative_solver gmres \
--iterative_t9 2 \
--nuc_xpath "[z <= 50]" \
--output_xml /output_directory/out_h2.xml \
--init_mass_frac "{h1; 0.3}" "{n; 0.7}" \
--tend 10 \
--xml_steps 2 \


Here, t9_0 is in GK; rho is in gm/cc, initial condition abundance is hydrogen 70% and neutron 30%, tend refers to the time scale which is in seconds.
