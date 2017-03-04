In case when multiple bidders are running on the the same host, communicator must be used to do MPI-like communication 
with the bidders. Communicator supports similar to MPI broadcast/gather operations.
The gather operation represented by collect() function of communicator. Collect function returns when either all bidders have responded or when the timer goes off, which ever comes first.  

Example \:
// or you can broadcast to your farm of multiple bidders on multiple remote machines
exchange_handler<DSL::GenericDSL> openrtb_handler_distributor(std::chrono::milliseconds(config.data().handler_timeout_v2));
    openrtb_handler_distributor
    .logger([](const std::string &data) {
        LOG(debug) << "request_data for distribution=" << data ;
    })
    .error_logger([](const std::string &data) {
        LOG(debug) << "request for distribution error " << data ;
    })
    .auction([n_bid,port](const openrtb::BidRequest &request) {
        std::vector<openrtb::BidResponse> responses;
        communicator<broadcast>()
        .outbound(port)
        .distribute(request)
        .collect<openrtb::BidResponse>(10ms, [&responses,n_bid](openrtb::BidResponse bid, auto done) {
            responses.push_back(bid);
            if ( responses.size() == n_bid) {
                done();
            }
        });
        return responses.empty() ? openrtb::BidResponse() : responses[0];
}); 